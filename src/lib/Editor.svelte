<script lang="ts">
	import { tick, untrack } from 'svelte';
	import { ArrowDown, ArrowUp, Bold, Check, Code, Copy, GripVertical, Italic, Link, RemoveFormatting, Strikethrough, Subscript, Superscript, Trash2, Underline, Ungroup } from '@lucide/svelte';
	import { rich, clean, textLen, splitAtCaret, atStart, atEnd, caretOffset, caretRect, caretAt, setCaret, removeBeforeCaret, onEdgeLine, focusAtEdge, toggleCode, plainText } from './dom';
	import { fromMarkdown, fromStored, inlineElement, plainHtml, toMarkdown, toStored } from './markdown';
	import { fromHtml } from './html';
	import { useCodeLanguages } from './code';
	import { provideText, useText, type Messages } from './i18n';
	import { provideInlinePlugins, useInlinePlugins } from './inline-plugins';
	import { ContextMenu, PopupContainer, createPopupManager, getPopupManager, portal, type ContextMenuItemConfig } from '@atom-forge/ui';
	import LinkPrompt from './LinkPrompt.svelte';
	import PluginHost from './PluginHost.svelte';
	import PropsBar from './PropsBar.svelte';
	import BlockMenu, { type MenuRow } from './editor/BlockMenu.svelte';
	import FormatBar from './editor/FormatBar.svelte';
	import { History } from './editor/history';
	import { matchMark } from './editor/automark';
	import InlineEdit from './editor/InlineEdit.svelte';
	import { createSweep } from './editor/sweep.svelte';
	import { createDrag, useHub } from './editor/drag.svelte';
	import { acceptsId, BUILT_IN_IDS, PALETTE_ITEMS, type Icon, type PaletteItem } from './palette';
	import { MAX_INDENT, newBlock, numbering, uid, type Block, type BlockPlugin, type BlockType, type InlinePlugin, type StoredBlock, type PropField, type Content, BUILT_IN_CONTENT, isMd, MD } from './types';


	interface Props {
		/** The document: built-in blocks as markdown snippets, plugin blocks with their props. */
		value?: StoredBlock[];
		readonly?: boolean;
		placeholder?: string;
		/** Built-in block types and plugin types offered in the slash menu, in this order. Shortcuts and paste respect it too. */
		palette?: string[];
		/** Custom blocks this editor can show and offer. */
		plugins?: BlockPlugin[];
		/** Set by plugins with nested blocks: a compact editor inside another block. */
		nested?: boolean;
		/** UI text in the host's language (English text -> translation); nested editors share their parent's. */
		messages?: Messages;
		/** Inline plugins (a formula inside the text…); nested editors share their parent's. */
		inlinePlugins?: InlinePlugin<any>[];
		/**
		 * One line of inline text: a single paragraph, no blocks. Enter and Shift+Enter add no line (Enter calls
		 * `onenter`), a paste is joined into one line, and there are no handles, block menus or slash menu. The
		 * formatting bar, the marks and the inline plugins work as in any paragraph. `InlineEditor` wraps this with a
		 * string value.
		 */
		oneline?: boolean;
		/** One-line editor: Enter was pressed (e.g. to move on to the next field). */
		onenter?: () => void;
	}
	let {
		value: doc = $bindable([]),
		readonly = false,
		placeholder: placeholderProp,
		palette: paletteProp,
		plugins = [],
		nested = false,
		messages,
		inlinePlugins: inlineProp,
		oneline = false,
		onenter
	}: Props = $props();

	provideText(() => messages);
	provideInlinePlugins(() => inlineProp);
	const inlinePlugins = useInlinePlugins();
	/** A stored block as the editor's block, its inline plugins as their elements. */
	const blockOf = (s: StoredBlock) => fromStored(s, { inlinePlugins: inlinePlugins() });
	// Popups (the link field) are atom-forge popups; the top editor has their container, nested editors share it.
	// svelte-ignore state_referenced_locally
	const popups = nested ? getPopupManager() : createPopupManager(getPopupManager());
	const tr = useText();
	const placeholder = $derived(placeholderProp ?? tr("Write something, or press '/' for blocks…"));

	// One level of nesting: an editor inside a block offers no block types that hold blocks themselves, nor unique
	// ones (those belong to the top level).
	// A one-line editor holds a paragraph only: no shortcut, paste or menu turns it into another block.
	const palette = $derived(
		(oneline ? [MD + 'p'] : (paletteProp ?? [...BUILT_IN_IDS, ...plugins.map((p) => p.type)])).filter((id) => {
			const p = plugins.find((x) => x.type === id);
			return !(nested && (p?.content === 'blocks' || p?.unique));
		})
	);
	const pluginOf = (type: string | undefined) => plugins.find((p) => p.type === type);
	/** Blocks the caret cannot enter from outside: dividers and plugin blocks. */
	const atomic = (b: Block) => b.type === 'hr' || b.type === 'plugin';
	/** Rendering on the server: the blocks' text goes into the markup (in the browser the `rich` action puts it in). */
	const ssr = typeof document === 'undefined';

	/* ------------------------------------------------------------ document io */

	// The editor works on html blocks; `doc` is their markdown form, written back on every change (not when read-only:
	// showing a document must not change it).
	const load = (d: StoredBlock[]) => (d.length ? d.map(blockOf) : [newBlock()]);
	let value = $state<Block[]>(load(doc));

	// The stored form of a built-in block, kept while the block does not change: typing in one block converts only that
	// block (its inline html goes through the DOM), and the others keep their objects, so a preview re-renders only it.
	// Plugin blocks are cheap to convert and keep their `props` and `blocks` objects anyway.
	const stored = new Map<string, { key: string; out: StoredBlock }>();
	function storedOf(b: Block): StoredBlock {
		if (b.type === 'plugin') return toStored(b);
		const key = `${b.type}|${b.indent}|${b.checked ?? ''}|${b.props?.lang ?? ''}|${b.props?.start ?? ''}|${b.html}`;
		const hit = stored.get(b.id);
		if (hit?.key === key) return hit.out;
		const out = toStored(b);
		stored.set(b.id, { key, out });
		return out;
	}

	// What we wrote last, and `doc` as read back after writing it (the host's state may wrap it in its own proxy).
	let written: StoredBlock[] | null = null;
	let readBack: unknown = untrack(() => doc);
	$effect(() => {
		const out = value.map(storedOf);
		if (stored.size > out.length * 2) for (const id of [...stored.keys()]) if (!value.some((b) => b.id === id)) stored.delete(id);
		if (untrack(() => readonly)) return;
		written = out;
		doc = out;
		readBack = untrack(() => doc);
	});
	// A document replaced from outside (not by our own write) is loaded again; an equal copy is not.
	$effect(() => {
		const d = doc;
		if (d === readBack) return;
		readBack = d;
		if (JSON.stringify(d) === JSON.stringify(written ?? untrack(() => value.map(storedOf)))) return;
		value = load(d);
		// Another document (or this one reverted by the editor around a nested one): the old steps no longer apply.
		untrack(() => forget());
	});

	/* ------------------------------------------------------------------ state */

	let root: HTMLDivElement;
	let focusedId = $state<string | null>(null);
	let selA = $state<string | null>(null); // block-selection anchor
	let selH = $state<string | null>(null); // block-selection head
	let slash = $state<{ id: string; query: string; x: number; y: number; up: boolean; index: number } | null>(null);
	let toolbar = $state<{ x: number; y: number } | null>(null);

	// State shared by an editor and every editor nested in its plugin blocks: blocks can be dragged between them,
	// and only the editor last worked in keeps a block selection.
	// A string, not an object: $state would proxy an object and break identity checks.
	const token = uid();
	const hub = useHub();

	$effect(() => {
		if (selA) hub.active = token;
	});
	$effect(() => {
		if (hub.active !== token) untrack(() => (selA = selH = null));
	});

	const idx = (id: string) => value.findIndex((b) => b.id === id);
	/** Puts blocks into the document before position `at`. */
	const insertAt = (at: number, ...blocks: Block[]) => (value = [...value.slice(0, at), ...blocks, ...value.slice(at)]);
	// Direct children only: a plugin row may hold a nested editor with its own blocks.
	const el = (id: string) => root?.querySelector<HTMLElement>(`[data-block="${id}"] > .body > .ce`) ?? null;
	const ownRow = (n: Element | null) => {
		let row = n?.closest<HTMLElement>('[data-block]') ?? null;
		while (row && row.parentElement !== root) row = row.parentElement?.closest<HTMLElement>('[data-block]') ?? null;
		return row;
	};
	const nums = $derived(numbering(value));

	const selSet = $derived.by(() => {
		if (!selA || !selH) return new Set<string>();
		const a = idx(selA);
		const h = idx(selH);
		if (a < 0 || h < 0) return new Set<string>();
		const [lo, hi] = a < h ? [a, h] : [h, a];
		return new Set(value.slice(lo, hi + 1).map((b) => b.id));
	});

	async function focusBlock(id: string, where: 'start' | 'end' | number = 'end') {
		await tick();
		const e = el(id);
		if (e) setCaret(e, where);
		else selectOnly(id);
	}

	/* ---------------------------------------------------------------- history */

	// A step holds the document as frozen copies of its blocks, and an unchanged block's copy is shared by every step
	// (a step costs only the blocks that changed, not the whole document).
	type Snap = { blocks: readonly Block[]; id: string | null; off: number };
	const copies = new Map<string, { key: string; copy: Block }>();
	function copyOf(b: Block): Block {
		const key = `${b.type}|${b.indent}|${b.checked ?? ''}|${b.plugin ?? ''}|${JSON.stringify(b.props ?? null)}|${JSON.stringify(b.blocks ?? null)}|${b.html}`;
		const hit = copies.get(b.id);
		if (hit?.key === key) return hit.copy;
		const copy = Object.freeze(JSON.parse(JSON.stringify($state.snapshot(b))) as Block);
		copies.set(b.id, { key, copy });
		return copy;
	}
	const take = (): Snap => {
		const e = focusedId ? el(focusedId) : null;
		const blocks = value.map(copyOf);
		// copies of deleted blocks: the steps that hold them keep them; the map does not need them
		if (copies.size > blocks.length * 2) for (const id of [...copies.keys()]) if (!value.some((b) => b.id === id)) copies.delete(id);
		return { blocks, id: focusedId, off: e ? caretOffset(e) : 0 };
	};
	const history = new History<Snap>(take, restore);
	const typed = () => history.typed();
	const mutate = (fn: () => void) => history.mutate(fn);
	const forget = () => history.forget();
	const undo = () => history.undo();
	const redo = () => history.redo();

	function restore(s: Snap) {
		// fresh objects: the editor changes its blocks in place, the step's copies stay as they are
		value = s.blocks.map((b) => JSON.parse(JSON.stringify(b)) as Block);
		selA = selH = null;
		slash = null;
		if (s.id && idx(s.id) >= 0) focusBlock(s.id, s.off);
	}

	/* ---------------------------------------------------------- block catalog */

	// The palette picks and orders the slash menu; plain text ('p') is always allowed as the fallback.
	// Labels and hints in the host's language; the slash menu finds a block by its English and translated words too.
	const catalog = $derived<PaletteItem[]>(
		[...PALETTE_ITEMS, ...plugins.map((p) => ({ ...p, id: p.type }))].map((it) => ({
			...it,
			label: tr(it.label),
			hint: tr(it.hint),
			keys: `${it.label} ${it.keys} ${tr(it.keys)}`
		}))
	);
	// A unique plugin leaves the menus once the document has one.
	const items = $derived(
		palette
			.map((id) => catalog.find((it) => it.id === id))
			.filter((it): it is PaletteItem => !!it && !(pluginOf(it.id)?.unique && value.some((b) => b.plugin === it.id)))
	);
	// Editor-side names: built-in kinds without the md: prefix (p, h1…), plugin types as they are.
	const allowed = $derived(new Set<string>(['p', ...palette.map((id) => (id.startsWith(MD) ? id.slice(MD.length) : id))]));

	/** Pasted blocks of a type outside the palette become plain text; dividers are dropped. */
	const fit = (blocks: Block[]) =>
		blocks
			.filter((b) => b.type !== 'hr' || allowed.has('hr'))
			.map((b) => {
				if (b.type !== 'plugin' && !allowed.has(b.type)) convert(b, 'p');
				return b;
			});

	type Cmd = 'bold' | 'italic' | 'underline' | 'strikeThrough' | 'subscript' | 'superscript' | 'code' | 'link' | 'plain';
	const tools: { cmd: Cmd; icon: Icon; title: string }[] = [
		{ cmd: 'bold', icon: Bold, title: 'Bold (Ctrl+B)' },
		{ cmd: 'italic', icon: Italic, title: 'Italic (Ctrl+I)' },
		{ cmd: 'underline', icon: Underline, title: 'Underline (Ctrl+U)' },
		{ cmd: 'strikeThrough', icon: Strikethrough, title: 'Strikethrough (Ctrl+Shift+X)' },
		{ cmd: 'subscript', icon: Subscript, title: 'Subscript (NO₂)' },
		{ cmd: 'superscript', icon: Superscript, title: 'Superscript (m²)' },
		{ cmd: 'code', icon: Code, title: 'Code (Ctrl+E)' },
		{ cmd: 'link', icon: Link, title: 'Link (Ctrl+K)' },
		{ cmd: 'plain', icon: RemoveFormatting, title: 'Plain text: remove the formatting (Ctrl+\\)' }
	];
	const hints: Partial<Record<BlockType, string>> = {
		h1: 'Heading 1',
		h2: 'Heading 2',
		h3: 'Heading 3',
		h4: 'Heading 4',
		h5: 'Heading 5',
		h6: 'Heading 6',
		ul: 'List item',
		ol: 'List item',
		todo: 'To-do',
		quote: 'Quote',
		code: 'Code'
	};
	const hintFor = (t: BlockType) => (hints[t] ? tr(hints[t]) : placeholder);

	const filtered = $derived(
		slash ? items.filter((it) => (it.label + ' ' + it.keys).toLowerCase().includes(slash!.query.toLowerCase())) : []
	);

	function convert(b: Block, type: BlockType) {
		b.type = type;
		if (type === 'todo') b.checked = false;
		else delete b.checked;
		if (type !== 'code') delete b.props;
		if (type === 'hr') b.html = '';
		delete b.plugin;
		delete b.blocks;
	}

	/* -------------------------------------------------------------- slash menu */

	function detectSlash(ce: HTMLElement, b: Block) {
		const sel = getSelection();
		if (oneline || !sel || !sel.rangeCount || !sel.isCollapsed || b.type === 'code') {
			slash = null;
			return;
		}
		const r = sel.getRangeAt(0);
		if (!ce.contains(r.startContainer)) {
			slash = null;
			return;
		}
		const pre = document.createRange();
		pre.selectNodeContents(ce);
		pre.setEnd(r.startContainer, r.startOffset);
		const m = /(?:^|[\s ])\/([^\s/]*)$/.exec(pre.toString());
		if (!m) {
			slash = null;
			return;
		}
		const rect = caretRect() ?? ce.getBoundingClientRect();
		const up = rect.bottom + 300 > innerHeight && rect.top > 300;
		slash = {
			id: b.id,
			query: m[1],
			x: Math.min(rect.left, innerWidth - 270),
			y: up ? rect.top - 6 : rect.bottom + 6,
			up,
			index: slash && slash.id === b.id && slash.query === m[1] ? slash.index : 0
		};
	}

	function applySlash(item: PaletteItem) {
		if (!slash) return;
		const b = value[idx(slash.id)];
		const ce = el(slash.id);
		if (!b || !ce) return;
		const n = slash.query.length + 1;
		slash = null;
		removeBeforeCaret(n);
		b.html = clean(ce.innerHTML);
		const off = caretOffset(ce);
		const plugin = pluginOf(item.id);
		if (plugin) return insertPlugin(b, plugin);
		const type = item.id.slice(MD.length) as BlockType;
		mutate(() => {
			convert(b, type);
			if (type === 'hr') {
				const i = idx(b.id);
				const nb = newBlock();
				insertAt(i + 1, nb);
				focusBlock(nb.id, 'start');
			} else focusBlock(b.id, off);
		});
	}

	// Plugin blocks made in this session: their fields start open (the others show only their small header).
	const fresh = new Set<string>();

	/** Puts a plugin block in place of an empty block (or after a filled one) and enters its nested editor. */
	async function insertPlugin(b: Block, plugin: BlockPlugin) {
		const pb = newBlock('plugin', '', {
			plugin: plugin.type,
			indent: b.indent,
			props: plugin.props(),
			...(plugin.content === 'blocks' ? { blocks: [{ type: 'md:p', text: '', indent: 0 }] } : {})
		});
		fresh.add(pb.id);
		const i = idx(b.id);
		mutate(() => {
			const keep = b.html ? [b] : [];
			const after = value[i + 1] ? [] : [newBlock()];
			value = [...value.slice(0, i), ...keep, pb, ...after, ...value.slice(i + 1)];
		});
		await tick();
		await tick();
		const inner = root.querySelector<HTMLElement>(`[data-block="${pb.id}"] .ce`);
		if (inner) setCaret(inner, 'start');
		else selectOnly(pb.id);
	}

	function handleSlashKey(e: KeyboardEvent): boolean {
		if (!slash || !filtered.length) return false;
		const n = filtered.length;
		if (e.key === 'ArrowDown') slash.index = (slash.index + 1) % n;
		else if (e.key === 'ArrowUp') slash.index = (slash.index - 1 + n) % n;
		else if (e.key === 'Enter' || e.key === 'Tab') applySlash(filtered[Math.min(slash.index, n - 1)]);
		else if (e.key === 'Escape') slash = null;
		else return false;
		e.preventDefault();
		return true;
	}

	/* ----------------------------------------------------------------- editing */

	function enter(b: Block, ce: HTMLElement) {
		const i = idx(b.id);
		const text = ce.textContent ?? '';

		if (b.type === 'p' && text === '---' && allowed.has('hr')) {
			mutate(() => {
				b.type = 'hr';
				b.html = '';
				const nb = newBlock();
				insertAt(i + 1, nb);
				focusBlock(nb.id, 'start');
			});
			return;
		}
		const fence = /^```([\w+#.-]*)$/.exec(text);
		if (b.type === 'p' && fence && allowed.has('code')) {
			mutate(() => {
				b.type = 'code';
				b.html = '';
				if (fence[1]) b.props = { lang: fence[1] };
				ce.innerHTML = '';
			});
			focusBlock(b.id, 'start');
			return;
		}
		if (!text && (b.type === 'ul' || b.type === 'ol' || b.type === 'todo' || b.type === 'quote')) {
			mutate(() => {
				if (b.indent > 0) b.indent--;
				else convert(b, 'p');
			});
			focusBlock(b.id, 'end');
			return;
		}

		const parts = splitAtCaret(ce);
		if (!parts) return;
		const pre = clean(parts[0]);
		const post = clean(parts[1]);

		if (!pre && post) {
			// Enter at the very start of a filled block pushes it down.
			mutate(() => {
				value = [...value.slice(0, i), newBlock(b.type, '', { indent: b.indent }), ...value.slice(i)];
			});
			return;
		}
		const type: BlockType = /^h\d$/.test(b.type) ? 'p' : b.type;
		const nb = newBlock(type, post, { indent: b.indent, ...(type === 'todo' ? { checked: false } : {}) });
		mutate(() => {
			b.html = pre;
			insertAt(i + 1, nb);
		});
		focusBlock(nb.id, 'start');
	}

	function goTo(i: number, up: boolean, x: number) {
		const t = value[i];
		if (!t) return;
		const te = el(t.id);
		if (!te) return selectOnly(t.id);
		const r = te.getBoundingClientRect();
		if (!caretAt(te, x, up ? r.bottom - 3 : r.top + 3)) setCaret(te, up ? 'end' : 'start');
	}

	function onKeydown(e: KeyboardEvent, b: Block) {
		if (e.isComposing || e.keyCode === 229) return;
		const ce = e.currentTarget as HTMLElement;
		const mod = e.metaKey || e.ctrlKey;
		const key = e.key;
		const i = idx(b.id);

		if (slash && handleSlashKey(e)) return;

		// One line: no new line or block from the keyboard. Enter goes to the host; Tab and Esc keep their native and
		// host meaning (focus, closing a modal); Ctrl+A selects the field's text; no block selection, turn or move.
		if (oneline) {
			if (key === 'Enter') {
				e.preventDefault();
				autoMark(ce, b, true);
				onenter?.();
				return;
			}
			if (key === 'Tab' || key === 'Escape') return;
			if (mod && (key === '/' || key.toLowerCase() === 'a' || (e.shiftKey && (key === 'ArrowUp' || key === 'ArrowDown')))) return;
		}

		if (mod) {
			const k = key.toLowerCase();
			let handled = true;
			if (k === 'z') {
				if (e.shiftKey) redo();
				else undo();
			} else if (k === 'y') redo();
			else if (k === 'b') fmt('bold');
			else if (k === 'i') fmt('italic');
			else if (k === 'u') fmt('underline');
			else if (k === 'e') fmt('code');
			else if (k === 'k') fmt('link');
			else if (k === '\\') fmt('plain');
			else if (k === 'x' && e.shiftKey) fmt('strikeThrough');
			else if (k === '/') {
				// The turn-into menu of this block, from the text.
				selectOnly(b.id);
				void openTurnByKey();
			}
			else if (k === 'a' && (!ce.textContent || getSelection()?.toString() === ce.textContent)) {
				selA = value[0].id;
				selH = value[value.length - 1].id;
				blurActive();
				root.focus();
			} else if (e.shiftKey && (key === 'ArrowUp' || key === 'ArrowDown')) nudge([b.id], key === 'ArrowUp' ? -1 : 1);
			else if (key === 'Enter' && b.type === 'code') {
				const nb = newBlock();
				mutate(() => insertAt(i + 1, nb));
				focusBlock(nb.id, 'start');
			} else handled = false;
			if (handled) return e.preventDefault();
		}

		if (key === 'Escape') {
			e.preventDefault();
			return selectOnly(b.id);
		}

		if (key === 'Enter') {
			e.preventDefault();
			if (b.type === 'code') {
				if (e.shiftKey) {
					const nb = newBlock();
					mutate(() => insertAt(i + 1, nb));
					focusBlock(nb.id, 'start');
				} else document.execCommand('insertLineBreak');
			} else if (e.shiftKey) document.execCommand('insertLineBreak');
			else {
				autoMark(ce, b, true);
				enter(b, ce);
			}
			return;
		}

		if (key === 'Tab') {
			e.preventDefault();
			const d = e.shiftKey ? -1 : 1;
			const n = Math.max(0, Math.min(MAX_INDENT, b.indent + d));
			if (n !== b.indent) {
				const off = caretOffset(ce);
				mutate(() => (b.indent = n));
				focusBlock(b.id, off);
			}
			return;
		}

		if (key === 'Backspace' && atStart(ce)) {
			e.preventDefault();
			if (b.indent > 0) return mutate(() => b.indent--);
			if (b.type !== 'p') return mutate(() => convert(b, 'p'));
			if (i === 0) return;
			const prev = value[i - 1];
			if (prev.type === 'hr') return mutate(() => (value = value.filter((x) => x.id !== prev.id)));
			if (prev.type === 'plugin') return selectOnly(prev.id);
			const off = textLen(prev.html);
			const merged = prev.html + clean(ce.innerHTML);
			mutate(() => {
				prev.html = merged;
				value = value.filter((x) => x.id !== b.id);
			});
			return void focusBlock(prev.id, off);
		}

		if (key === 'Delete' && atEnd(ce)) {
			const next = value[i + 1];
			if (!next) return;
			e.preventDefault();
			if (next.type === 'hr') return mutate(() => (value = value.filter((x) => x.id !== next.id)));
			if (next.type === 'plugin') return selectOnly(next.id);
			const off = textLen(ce.innerHTML);
			const merged = clean(ce.innerHTML) + next.html;
			mutate(() => {
				b.html = merged;
				value = value.filter((x) => x.id !== next.id);
			});
			return void focusBlock(b.id, off);
		}

		// Shift+arrow past the start or end of the block's text continues as a selection of whole blocks.
		if ((key === 'ArrowUp' || key === 'ArrowDown') && e.shiftKey && !e.altKey && !mod) {
			const up = key === 'ArrowUp';
			const next = value[i + (up ? -1 : 1)];
			if (next && focusAtEdge(ce, up)) {
				e.preventDefault();
				selA = b.id;
				selH = next.id;
				slash = null;
				blurActive();
				root.focus({ preventScroll: true });
			}
			return;
		}

		if ((key === 'ArrowUp' || key === 'ArrowDown') && !e.shiftKey && !e.altKey && !mod) {
			const up = key === 'ArrowUp';
			if (onEdgeLine(ce, up) && value[i + (up ? -1 : 1)]) {
				e.preventDefault();
				const cr = caretRect();
				goTo(i + (up ? -1 : 1), up, cr ? cr.left : ce.getBoundingClientRect().left);
			}
			return;
		}
		if (key === 'ArrowLeft' && !e.shiftKey && !mod && atStart(ce) && i > 0) {
			e.preventDefault();
			const p = value[i - 1];
			return atomic(p) ? selectOnly(p.id) : void focusBlock(p.id, 'end');
		}
		if (key === 'ArrowRight' && !e.shiftKey && !mod && atEnd(ce) && i < value.length - 1) {
			e.preventDefault();
			const n = value[i + 1];
			return atomic(n) ? selectOnly(n.id) : void focusBlock(n.id, 'start');
		}
	}

	function onBeforeInput(e: InputEvent) {
		if (e.inputType === 'historyUndo') {
			e.preventDefault();
			undo();
		} else if (e.inputType === 'historyRedo') {
			e.preventDefault();
			redo();
		}
	}

	function onInput(e: Event, b: Block) {
		const ce = e.currentTarget as HTMLElement;
		if (ce.innerHTML === '<br>') ce.innerHTML = '';
		const text = ce.textContent ?? '';

		if (b.type === 'p' && (e as InputEvent).inputType === 'insertText') {
			const m = /^(#{1,6}|[-*+]|\d{1,3}\.|\[\s?\]|>)[\s ]$/.exec(text);
			const t = m?.[1];
			const type: BlockType | null = !t
				? null
				: t[0] === '#' ? (`h${t.length}` as BlockType) : t === '>' ? 'quote' : t[0] === '[' ? 'todo' : /\d/.test(t[0]) ? 'ol' : 'ul';
			if (type && allowed.has(type)) {
				mutate(() => {
					ce.innerHTML = '';
					b.html = '';
					convert(b, type);
				});
				slash = null;
				return void focusBlock(b.id, 'start');
			}
		}
		typed();
		b.html = ce.innerHTML;
		if ((e as InputEvent).inputType === 'insertText' && autoMark(ce, b)) return;
		detectSlash(ce, b);
	}

	/** The editor's own clipboard format: the copied blocks in their stored form, beside their markdown. */
	const CLIP = 'application/x-brickee+json';

	/**
	 * Blocks from the editor's clipboard format, or null when it is missing, of another version or malformed. Each block
	 * carries its markdown form as the copying editor wrote it, for an editor that cannot hold the block (`md`).
	 */
	function fromClip(data: string | undefined): (Block & { md?: string })[] | null {
		if (!data) return null;
		try {
			const clip = JSON.parse(data);
			const ok = (s: unknown, depth: number): s is StoredBlock => {
				const b = s as StoredBlock;
				return (
					!!b && typeof b === 'object' && typeof b.type === 'string' && Number.isInteger(b.indent) && b.indent >= 0 && b.indent <= MAX_INDENT &&
					(b.text === undefined || typeof b.text === 'string') &&
					(b.props === undefined || (typeof b.props === 'object' && !Array.isArray(b.props))) &&
					(b.blocks === undefined || (depth === 0 && Array.isArray(b.blocks) && b.blocks.every((x) => ok(x, 1))))
				);
			};
			if (clip?.v !== 1 || !Array.isArray(clip.blocks) || clip.blocks.length > 2000 || !clip.blocks.every((x: unknown) => ok(x, 0))) return null;
			const md: unknown[] = Array.isArray(clip.md) ? clip.md : [];
			return (clip.blocks as StoredBlock[]).map((s, n) => ({ ...blockOf(s), md: typeof md[n] === 'string' ? (md[n] as string) : undefined }));
		} catch {
			return null;
		}
	}

	/**
	 * Pasted blocks this editor can hold: a plugin block it does not offer (or a unique one it already has) falls back
	 * to its markdown form; built-in types outside the palette become text (fit).
	 */
	function admit(blocks: (Block & { md?: string })[]): Block[] {
		const has = new Set(value.filter((b) => b.type === 'plugin').map((b) => b.plugin));
		const offered = plugins.filter((p) => allowed.has(p.type));
		return fit(
			blocks.flatMap(({ md, ...b }): Block[] => {
				if (b.type !== 'plugin') return [b];
				const p = pluginOf(b.plugin);
				if (p && allowed.has(p.type) && !(p.unique && has.has(p.type))) {
					if (p.unique) has.add(p.type);
					return [b];
				}
				return fromMarkdown(md ?? toMarkdown([b], { plugins }), { plugins: offered, inlinePlugins: inlinePlugins() }).map((x) => ({ ...x, indent: Math.min(MAX_INDENT, x.indent + b.indent) }));
			})
		);
	}

	/**
	 * What a paste brings, as blocks: our own blocks as they were, otherwise formatted HTML (a web page, Google Docs,
	 * Word), otherwise markdown text; a GFM table goes to a plugin that takes tables, if this editor offers one.
	 */
	function pasted(data: DataTransfer | null): Block[] | null {
		const own = fromClip(data?.getData(CLIP));
		if (own) return admit(own);
		const offered = { plugins: plugins.filter((p) => allowed.has(p.type)), inlinePlugins: inlinePlugins() };
		const html = data?.getData('text/html');
		if (html) return fit(fromHtml(html, offered));
		const text = data?.getData('text/plain');
		return text == null ? null : fit(fromMarkdown(text.replace(/\r/g, ''), offered));
	}

	/** An inline plugin's element (a not editable span carrying its markdown form), ready to go into a block. */
	function elementOf(p: InlinePlugin<any>, data: Record<string, string>): HTMLElement {
		const t = document.createElement('template');
		t.innerHTML = inlineElement(p, data, true);
		return t.content.firstElementChild as HTMLElement;
	}

	/** The data of an inline element, read back from its markdown form. */
	function dataOf(p: InlinePlugin<any>, md: string): Record<string, string> | null {
		const m = new RegExp(p.pattern.source, p.pattern.flags.replace('g', '')).exec(md);
		return m ? p.parse([...m].map((g) => g ?? '')) : null;
	}

	/**
	 * Edits an inline element in its popup: new data replaces it, '' removes it. A new element (from the toolbar, with
	 * nothing selected) that is left empty goes away.
	 */
	async function editInline(span: HTMLElement, b: Block, fresh = false) {
		const p = inlinePlugins().find((x) => x.type === span.dataset.inline);
		const ce = span.closest<HTMLElement>('.ce');
		const data = p && dataOf(p, span.dataset.md ?? '');
		if (!p || !ce || !data) return;
		const r = span.getBoundingClientRect();
		const next: Record<string, string> | '' | undefined = await popups.open.component(InlineEdit, { plugin: p, data, fresh, tr }, { pos: { clientX: r.left, clientY: r.bottom } });
		const remove = next === '' || (fresh && next === undefined) || (next && Object.values(next).every((v) => !v.trim()));
		if (next === undefined && !remove) return;
		mutate(() => {
			if (remove) span.remove();
			else if (next) span.replaceWith(elementOf(p, next));
			b.html = ce.innerHTML;
		});
		ce.focus({ preventScroll: true });
	}

	/** A click on an inline element (a formula) opens its popup. */
	function onInlineClick(e: MouseEvent, b: Block) {
		const span = (e.target as Element).closest<HTMLElement>('[data-inline]');
		if (!span || readonly || !e.currentTarget || !(e.currentTarget as Element).contains(span)) return;
		e.preventDefault();
		void editInline(span, b);
	}

	/** The toolbar's button of an inline plugin: the selected text becomes its element (an empty one opens its popup). */
	function insertInline(p: InlinePlugin<any>, ce: HTMLElement, b: Block) {
		const sel = getSelection();
		if (!sel?.rangeCount) return;
		const range = sel.getRangeAt(0);
		const text = range.toString();
		const el = elementOf(p, p.create(text));
		mutate(() => {
			range.deleteContents();
			range.insertNode(el);
			const after = document.createTextNode('\u200B');
			el.after(after);
			const at = document.createRange();
			at.setStart(after, 1);
			at.collapse(true);
			sel.removeAllRanges();
			sel.addRange(at);
			b.html = ce.innerHTML;
		});
		toolbar = null;
		if (!text.trim()) void editInline(el, b, true);
	}

	/**
	 * Inline markdown while typing (see editor/automark.ts): the marked text the caret ends turns into its mark. Only
	 * within the caret's text node, so it never reaches across an existing mark, and never in code. The text as typed is
	 * an undo step of its own: Ctrl+Z right after brings back the `**…**`.
	 */
	function autoMark(ce: HTMLElement, b: Block, closing = false): boolean {
		if (b.type === 'code' || readonly) return false;
		const sel = getSelection();
		if (!sel?.rangeCount || !sel.isCollapsed) return false;
		const caret = sel.getRangeAt(0);
		const node = caret.startContainer;
		if (!(node instanceof Text) || !ce.contains(node) || node.parentElement?.closest('code')) return false;
		const typing = inlinePlugins().flatMap((p) => (p.typing ? [{ type: p.type, ...p.typing }] : []));
		const m = matchMark(node.data.slice(0, caret.startOffset), closing, typing);
		if (!m || (m.tag === 'a' && node.parentElement?.closest('a'))) return false;
		const plugin = m.tag === 'inline' ? inlinePlugins().find((p) => p.type === m.type) : undefined;
		if (m.tag === 'inline' && !plugin) return false;
		mutate(() => {
			const range = document.createRange();
			range.setStart(node, m.start);
			range.setEnd(node, m.end);
			range.deleteContents();
			const el = plugin ? elementOf(plugin, plugin.create(m.text)) : document.createElement(m.tag);
			if (m.href) el.setAttribute('href', m.href);
			if (!plugin) el.textContent = m.text;
			range.insertNode(el);
			// The caret after the mark (and after the space or punctuation that closed it), outside the mark: a zero-width
			// space holds it there when nothing follows (the markdown conversion drops it).
			let next = el.nextSibling;
			if (!(next instanceof Text)) el.after((next = document.createTextNode('\u200B')));
			else if (!next.data) next.data = '\u200B';
			const at = document.createRange();
			const t = next as Text;
			at.setStart(t, Math.min(t.length, m.tag === 'code' || m.tag === 'a' || closing ? (t.data[0] === '\u200B' ? 1 : 0) : 1));
			at.collapse(true);
			sel.removeAllRanges();
			sel.addRange(at);
			b.html = ce.innerHTML;
		});
		return true;
	}

	function onPaste(e: ClipboardEvent, b: Block) {
		const data = e.clipboardData;
		// Files (a copied image, a screenshot) to a plugin that takes them; an empty block makes room for it.
		const files = [...(data?.files ?? [])];
		if (files.length && b.type !== 'code' && fileTakers().length) {
			e.preventDefault();
			const ce = e.currentTarget as HTMLElement;
			void takeFiles(files, idx(b.id) + 1, clean(ce.innerHTML) ? undefined : b);
			return;
		}
		const text = data?.getData('text/plain');
		const rich = b.type !== 'code' && (data?.types.includes(CLIP) || data?.types.includes('text/html'));
		if (!rich && text == null) return;
		e.preventDefault();
		const ce = e.currentTarget as HTMLElement;
		const norm = (text ?? '').replace(/\r/g, '');

		// One line: plain text with its lines joined by a space; formatted text (markdown, a web page) keeps its marks,
		// its blocks joined into one line (dividers and plugin blocks dropped).
		if (oneline) {
			if (!rich) {
				const line = norm.replace(/\s*\n\s*/g, ' ').trim();
				if (line) document.execCommand('insertText', false, line);
				return;
			}
			const parts = splitAtCaret(ce);
			if (!parts) return;
			const pre = clean(parts[0]);
			const mid = (pasted(data) ?? [])
				.filter((p) => !atomic(p))
				.map((p) => p.html.replace(/<br\s*\/?>/gi, ' '))
				.join(' ');
			mutate(() => (b.html = pre + mid + clean(parts[1])));
			focusBlock(b.id, textLen(pre + mid));
			return;
		}

		// Plain text into a code block, or a single line of plain text: typed in as it is.
		if (!rich && (b.type === 'code' || !norm.includes('\n'))) {
			norm.split('\n').forEach((line, n) => {
				if (n) document.execCommand('insertLineBreak');
				if (line) document.execCommand('insertText', false, line);
			});
			return;
		}
		const parsed = pasted(data) ?? [];
		if (!parsed.length) return;
		const parts = splitAtCaret(ce);
		if (!parts) return;
		const pre = clean(parts[0]);
		const post = clean(parts[1]);
		const i = idx(b.id);

		// An empty block takes pasted plugin blocks or dividers in its place.
		if (!pre && !post && atomic(parsed[0])) {
			mutate(() => (value = [...value.slice(0, i), ...parsed, ...value.slice(i + 1)]));
			const last = parsed[parsed.length - 1];
			if (atomic(last)) selectOnly(last.id);
			else focusBlock(last.id, 'end');
			return;
		}
		let rest = parsed;
		const first = parsed[0];
		let curHtml = pre;
		if (!pre && first.type !== 'hr' && first.type !== 'plugin') {
			b.type = first.type;
			b.indent = first.indent;
			if (first.type === 'todo') b.checked = first.checked;
			if (first.props) b.props = first.props;
			else delete b.props;
			curHtml = first.html;
			rest = parsed.slice(1);
		} else if (first.type === 'p') {
			curHtml = pre + first.html;
			rest = parsed.slice(1);
		}
		// Text after the caret goes into the last pasted block, or a new paragraph after a pasted plugin block or divider.
		if (post && rest.length && atomic(rest[rest.length - 1])) rest = [...rest, newBlock('p', '')];
		const target = rest.length ? rest[rest.length - 1] : b;
		const off = textLen(target === b ? curHtml : target.html);
		mutate(() => {
			if (target === b) curHtml += post;
			else target.html += post;
			b.html = curHtml;
			insertAt(i + 1, ...rest);
		});
		if (atomic(target)) selectOnly(target.id);
		else focusBlock(target.id, off);
	}

	/** Pasting while whole blocks are selected: the blocks go in after the selection. */
	function onRootPaste(e: ClipboardEvent) {
		if (e.target !== root || readonly || !selH) return;
		const at = Math.max(...value.map((b, n) => (selSet.has(b.id) ? n : -1))) + 1;
		const files = [...(e.clipboardData?.files ?? [])];
		if (files.length && fileTakers().length) {
			e.preventDefault();
			void takeFiles(files, at);
			return;
		}
		const parsed = pasted(e.clipboardData) ?? [];
		e.preventDefault();
		if (!parsed.length) return;
		mutate(() => insertAt(at, ...parsed));
		selA = parsed[0].id;
		selH = parsed[parsed.length - 1].id;
	}

	/* ---------------------------------------------------------- inline format */

	function fmt(cmd: Cmd | `inline:${string}`) {
		const ce = focusedId ? el(focusedId) : null;
		const b = focusedId ? value[idx(focusedId)] : null;
		if (!ce || !b) return;
		if (cmd.startsWith('inline:')) {
			const p = inlinePlugins().find((x) => `inline:${x.type}` === cmd);
			return void (p && insertInline(p, ce, b));
		}
		typed();
		if (cmd === 'code') toggleCode(ce);
		else if (cmd === 'plain') plainText(ce);
		else if (cmd === 'link') {
			const sel = getSelection()!;
			if (!sel.rangeCount) return;
			return void askLink(ce, b, sel.getRangeAt(0).cloneRange());
		} else document.execCommand(cmd);
		b.html = ce.innerHTML;
	}

	/** The link field below the selection; the selection is put back before the link is set (or removed with ''). */
	async function askLink(ce: HTMLElement, b: Block, saved: Range) {
		const r = saved.getBoundingClientRect();
		const node = saved.commonAncestorContainer;
		const href = (node instanceof Element ? node : node.parentElement)?.closest('a')?.getAttribute('href') ?? '';
		const url: string | undefined = await popups.open.component(LinkPrompt, { href, tr }, { pos: { clientX: r.left, clientY: r.bottom } });
		if (url === undefined) return;
		ce.focus({ preventScroll: true });
		const sel = getSelection()!;
		sel.removeAllRanges();
		sel.addRange(saved);
		typed();
		if (url === '') document.execCommand('unlink');
		else document.execCommand('createLink', false, /^(https?:|mailto:|tel:|\/(?!\/))/.test(url) ? url : 'https://' + url);
		b.html = ce.innerHTML;
	}

	function onSelChange() {
		if (slash) {
			const e = el(slash.id);
			const b = value[idx(slash.id)];
			if (e && b) detectSlash(e, b);
			else slash = null;
		}
		const sel = getSelection();
		if (readonly || !sel || sel.isCollapsed || !sel.rangeCount) return void (toolbar = null);
		const r = sel.getRangeAt(0);
		const a = r.commonAncestorContainer;
		const host = (a instanceof Element ? a : a.parentElement)?.closest('.ce');
		if (!host || host.closest('.editor') !== root) return void (toolbar = null);
		const rect = r.getBoundingClientRect();
		toolbar = { x: rect.left + rect.width / 2, y: rect.top };
	}

	/* --------------------------------------------------------- block selection */

	function blurActive() {
		(document.activeElement as HTMLElement | null)?.blur?.();
	}
	function selectOnly(id: string) {
		selA = selH = id;
		slash = null;
		blurActive();
		root.focus({ preventScroll: true });
		root.querySelector(`[data-block="${id}"]`)?.scrollIntoView({ block: 'nearest' });
	}

	function deleteSelected() {
		const ids = new Set(selSet);
		if (!ids.size) return;
		const first = value.findIndex((b) => ids.has(b.id));
		mutate(() => {
			let rest = value.filter((b) => !ids.has(b.id));
			if (!rest.length) rest = [newBlock()];
			value = rest;
		});
		selA = selH = null;
		const t = value[first - 1] ?? value[0];
		if (atomic(t)) selectOnly(t.id);
		else focusBlock(t.id, first > 0 ? 'end' : 'start');
	}

	function nudge(ids: string[], dir: -1 | 1) {
		const pos = value.map((b, i) => (ids.includes(b.id) ? i : -1)).filter((i) => i >= 0);
		if (!pos.length) return;
		const lo = pos[0];
		const hi = pos[pos.length - 1];
		if ((dir < 0 && lo === 0) || (dir > 0 && hi === value.length - 1)) return;
		const fid = focusedId;
		const fe = fid ? el(fid) : null;
		const off = fe ? caretOffset(fe) : 0;
		mutate(() => {
			const arr = [...value];
			const seg = arr.splice(lo, hi - lo + 1);
			arr.splice(lo + dir, 0, ...seg);
			value = arr;
		});
		if (fid) focusBlock(fid, off);
	}

	function onRootKey(e: KeyboardEvent) {
		// Undo and redo pressed inside a plugin's own field (a table cell): this editor's history, not the field's
		// native one (which the next re-render would lose anyway). A nested editor handles its own and prevents this.
		const mod0 = e.metaKey || e.ctrlKey;
		const k0 = e.key.toLowerCase();
		if (mod0 && (k0 === 'z' || k0 === 'y') && !e.defaultPrevented && e.target !== root && !(e.target as Element).closest?.('.ce')) {
			e.preventDefault();
			if (k0 === 'y' || e.shiftKey) redo();
			else undo();
			return;
		}
		// a one-line editor has no block selection
		if (oneline || e.target !== root || !selSet.size || !selH) return;
		if (onTurnKey(e)) return;
		// From the keyboard on selected blocks: '/' or Ctrl+/ opens the turn-into menu, the menu key (Shift+F10) the block menu.
		if (!readonly && (e.key === '/' || e.key === 'ContextMenu' || (e.shiftKey && e.key === 'F10'))) {
			e.preventDefault();
			if (e.key === '/') return void openTurnByKey();
			const handle = root.querySelector(`[data-block="${selH}"] > .gutter .handle`);
			return void (handle && openBlockMenu({ anchor: handle, align: 'side' }));
		}
		const mod = e.metaKey || e.ctrlKey;
		const key = e.key;
		const h = idx(selH);
		if (key === 'ArrowUp' || key === 'ArrowDown') {
			e.preventDefault();
			const d = key === 'ArrowUp' ? -1 : 1;
			if (mod && e.shiftKey) return nudge([...selSet], d);
			const n = Math.max(0, Math.min(value.length - 1, h + d));
			selH = value[n].id;
			if (!e.shiftKey) selA = selH;
			root.querySelector(`[data-block="${selH}"]`)?.scrollIntoView({ block: 'nearest' });
		} else if (key === 'Backspace' || key === 'Delete') {
			e.preventDefault();
			deleteSelected();
		} else if (key === 'Enter') {
			e.preventDefault();
			const b = value[h];
			selA = selH = null;
			if (el(b.id)) focusBlock(b.id, 'end');
			else {
				const nb = newBlock();
				mutate(() => insertAt(h + 1, nb));
				focusBlock(nb.id, 'start');
			}
		} else if (key === 'Escape') {
			// Not prevented on purpose: the first Escape selects the block, the second leaves the selection and reaches the
			// host too, so an editor in a modal or drawer can still be closed from the keyboard.
			const b = value[h];
			selA = selH = null;
			if (el(b.id)) focusBlock(b.id, 'end');
		} else if (mod && key.toLowerCase() === 'a') {
			e.preventDefault();
			selA = value[0].id;
			selH = value[value.length - 1].id;
		} else if (mod && key.toLowerCase() === 'z') {
			e.preventDefault();
			if (e.shiftKey) redo();
			else undo();
		} else if (mod && key.toLowerCase() === 'y') {
			e.preventDefault();
			redo();
		}
	}

	function onCopy(e: ClipboardEvent, cut = false) {
		if (!selSet.size) return;
		e.preventDefault();
		const blocks = value.filter((b) => selSet.has(b.id));
		e.clipboardData?.setData('text/plain', toMarkdown(blocks, { plugins }));
		// The blocks as they are, for pasting into this or another editor (the markdown is for everything else).
		e.clipboardData?.setData(
			CLIP,
			JSON.stringify({ v: 1, blocks: blocks.map((b) => $state.snapshot(toStored(b))), md: blocks.map((b) => toMarkdown([b], { plugins })) })
		);
		if (cut) deleteSelected();
	}

	/**
	 * A click on the handle selects the block and opens its block menu; shift extends the selection instead.
	 */
	function onHandleClick(e: MouseEvent, b: Block) {
		turn = null;
		if (e.shiftKey && selA) {
			selH = b.id;
			blurActive();
			root.focus({ preventScroll: true });
			return;
		}
		// Clicking inside a block selection keeps it, so the menu acts on all of those blocks.
		if (selSet.has(b.id)) {
			blurActive();
			root.focus({ preventScroll: true });
		} else selectOnly(b.id);
		void openBlockMenu({ anchor: e.currentTarget as HTMLElement, align: 'side' });
	}

	/** The turn-into menu for the selected blocks, beside `anchor` (a handle). */
	function openTurn(anchor: Element) {
		const r = anchor.getBoundingClientRect();
		const up = r.bottom + 340 > innerHeight && r.top > 340;
		turn = { x: Math.min(r.right + 6, innerWidth - 250), y: up ? r.bottom : r.top, up, index: 0 };
	}

	/** From the keyboard ('/'): the turn-into menu of the selected blocks, beside the handle of the selection's head. */
	async function openTurnByKey() {
		await tick();
		const handle = selH ? root.querySelector(`[data-block="${selH}"] > .gutter .handle`) : null;
		if (handle) openTurn(handle);
	}

	/** What a pick in the block menu does. */
	type MenuPick = { k: 'add'; after: 0 | 1; item: PaletteItem } | { k: 'opt'; opt: TurnOption };

	/**
	 * The block menu of the selected blocks: the ui's context menu (its submenus open beside it). Add a block above or
	 * below (a submenu of the block types), Turn into (a submenu of what they can become), Duplicate, Move up / down,
	 * Unwrap, Delete. Text rows only: the ui's icon slot draws its own icon package, not @lucide/svelte.
	 */
	async function openBlockMenu(at: { anchor: Element; align: 'side' } | { pos: { clientX: number; clientY: number } }) {
		const sel = selected;
		if (!sel.length) return;
		const { types, acts } = menuSets;
		// The rows act themselves and close this editor's popup: a resolving row would resolve the app's root popup
		// manager, not this editor's own one.
		const pick = (v: MenuPick) => ({
			onclick: () => {
				popups.close();
				if (v.k === 'add') void addTyped(v.after ? sel[sel.length - 1] : sel[0], v.after, v.item);
				else applyOption(v.opt, sel);
			}
		});
		const addRows = (after: 0 | 1): ContextMenuItemConfig[] => items.map((item) => ({ label: item.label, ...pick({ k: 'add', after, item }) }));
		const row = (opt: TurnOption): ContextMenuItemConfig => {
			const v = optionView(opt);
			return {
				label: v.label,
				disabled: 'current' in opt && opt.current,
				warning: opt.kind === 'delete',
				...pick({ k: 'opt', opt })
			};
		};
		const config: ContextMenuItemConfig[] = [
			{ label: tr('Add a block above'), submenu: addRows(0) },
			{ label: tr('Add a block below'), submenu: addRows(1) }
		];
		if (types.length) config.push({ label: tr('Turn into'), submenu: types.map(row) });
		config.push({ separator: true });
		for (const o of acts) {
			if (o.kind === 'delete') config.push({ separator: true });
			config.push(row(o));
		}
		await popups.open.component(ContextMenu, { config }, at);
	}

	/** A new block of `item` above (`after` 0) or below (1) `b`: text gets the caret, a plugin block is selected. */
	async function addTyped(b: Block, after: 0 | 1, item: PaletteItem) {
		const plugin = pluginOf(item.id);
		const nb = plugin
			? newBlock('plugin', '', {
					plugin: plugin.type,
					indent: b.indent,
					props: plugin.props(),
					...(plugin.content === 'blocks' ? { blocks: [{ type: 'md:p', text: '', indent: 0 }] } : {})
				})
			: newBlock('p', '', { indent: b.indent });
		if (plugin) fresh.add(nb.id);
		else convert(nb, item.id.slice(MD.length) as BlockType);
		mutate(() => insertAt(idx(b.id) + after, nb));
		selA = selH = null;
		await tick();
		if (plugin || nb.type === 'hr') selectOnly(nb.id);
		else focusBlock(nb.id, 'start');
	}

	/**
	 * A right click on a block: its block menu at the pointer. In the text of a block that is not selected the browser's
	 * own menu stays (spelling, copy and paste); a nested editor handles its own blocks.
	 */
	function onContext(e: MouseEvent) {
		if (readonly || oneline) return;
		const t = e.target as Element;
		const row = ownRow(t);
		const id = row?.dataset.block;
		if (!id || (!selSet.has(id) && t.closest('[contenteditable="true"], input, textarea, select'))) return;
		e.preventDefault();
		e.stopPropagation();
		if (selSet.has(id)) {
			blurActive();
			root.focus({ preventScroll: true });
		} else selectOnly(id);
		void openBlockMenu({ pos: e });
	}

	/* ------------------------------------------------------ properties panel */

	// Plugin blocks and code blocks show their tag and fields on their top (PropsBar); read-only, a code block shows its
	// language in its corner.
	// Free text, or a dropdown when the host gives a list (provideCodeLanguages). A stored language missing from the
	// list stays an option, so opening an older document loses nothing.
	const codeLanguages = useCodeLanguages();
	const codeFields = (b: Block): PropField[] => {
		const list = codeLanguages();
		if (!list.length)
			// Only characters an opening fence can carry (```c++, ```objective-c).
			return [{ key: 'lang', label: 'Language', kind: 'text', placeholder: 'e.g. ts, py, css', parse: (s) => s.replace(/[^\w+#.-]/g, '') }];
		const lang = typeof b.props?.lang === 'string' ? b.props.lang : '';
		const options = [{ value: '', label: 'None' }, ...list.map((l) => ({ value: l.value, label: l.label ?? l.value }))];
		if (lang && !list.some((l) => l.value === lang)) options.push({ value: lang, label: lang });
		return [{ key: 'lang', label: 'Language', kind: 'select', options }];
	};
	const codeTag = (b: Block) => [tr('code'), b.props?.lang].filter(Boolean).join(' · ');
	function tagOf(b: Block) {
		const p = pluginOf(b.plugin);
		return p ? p.tag(b.props ?? {}).split(' · ').map((s) => tr(s)).join(' · ') : (b.plugin ?? '');
	}

	const fieldText = (b: Block, f: PropField) => {
		const v = b.props?.[f.key];
		return f.format ? f.format(v) : v == null ? '' : String(v);
	};

	/**
	 * A change from a plugin's view (a table cell, a nested editor): an undo step like typing, but only when the value
	 * really differs (a nested editor writes its document back when it mounts).
	 */
	function pluginChange(b: Block, key: 'props' | 'blocks', v: Block['props'] | StoredBlock[]) {
		if (JSON.stringify(v) === JSON.stringify(b[key])) return;
		typed();
		if (key === 'props') b.props = v as Block['props'];
		else b.blocks = v as StoredBlock[];
	}

	/** Sets one property to a value as it is ('' or undefined removes it). */
	function setValue(b: Block, key: string, v: unknown) {
		typed();
		const next = { ...(b.props ?? {}) };
		if (v === '' || v == null) delete next[key];
		else next[key] = v;
		b.props = next;
	}
	/** Sets one property from its field's text ('' removes it) and returns the text as it is now kept. */
	function setProp(b: Block, f: PropField, raw: string) {
		const v = f.parse ? f.parse(raw) : raw;
		typed();
		const next = { ...(b.props ?? {}) };
		if (v === '' || v == null) delete next[f.key];
		else next[f.key] = v;
		b.props = next;
		return fieldText(b, f);
	}

	/* --------------------------------------------------------- turn-into menu */

	// Opened from the handle. What a block can turn into depends on what it holds (see Content):
	//  - text <-> text keeps the formatting; text -> plain (code) keeps only the letters; plain -> text as is;
	//  - a type without content (divider, map, image) only replaces empty blocks or other contentless ones;
	//  - a type with nested blocks (box) wraps the selected blocks; "Unwrap" moves a box's blocks out;
	//  - a box can become another box-like type with its blocks; same-named props carry over.
	type TurnOption =
		| { kind: 'type'; item: PaletteItem; type: BlockType; current: boolean; lossy: boolean }
		| { kind: 'wrap'; item: PaletteItem; plugin: BlockPlugin; current: boolean }
		| { kind: 'retype'; item: PaletteItem; plugin: BlockPlugin; current: boolean }
		| { kind: 'duplicate' }
		| { kind: 'up' }
		| { kind: 'down' }
		| { kind: 'unwrap' }
		| { kind: 'delete' };

	// The turn-into menu from the keyboard ('/'); the handle and the right click open the block menu (openBlockMenu).
	let turn = $state<{ x: number; y: number; up: boolean; index: number } | null>(null);

	/** Null for an unknown plugin type: it can only be deleted. */
	const contentOf = (b: Block): Content | null =>
		b.type === 'plugin' ? (pluginOf(b.plugin)?.content ?? null) : BUILT_IN_CONTENT[b.type];
	const emptyOrNone = (b: Block) => contentOf(b) === 'none' || ((contentOf(b) === 'text' || contentOf(b) === 'plain') && !b.html);
	const formatted = (html: string) => /<(?!br\b)[a-z]/i.test(html);

	const selected = $derived(value.filter((b) => selSet.has(b.id)));
	/** A block's palette id (as stored: 'md:p', or the plugin's type). */
	const paletteId = (b: Block) => (b.type === 'plugin' ? (b.plugin ?? '') : MD + b.type);

	const menuSets = $derived.by((): { types: TurnOption[]; acts: TurnOption[] } => {
		const sel = selected;
		if (!sel.length) return { types: [], acts: [] };
		const kinds = sel.map(contentOf);
		const known = kinds.every((k) => k !== null);
		// No nested blocks among them: these can change type or be wrapped.
		const flat = known && kinds.every((k) => k !== 'blocks');
		const single = sel.length === 1 ? sel[0] : null;
		const out: TurnOption[] = [];
		for (const item of items) {
			const plugin = pluginOf(item.id);
			if (plugin) {
				const current = single?.plugin === plugin.type;
				if (plugin.content === 'blocks') {
					// only into a container that takes every block going in
					if (flat && sel.every((b) => acceptsId(plugin.accepts, paletteId(b)))) out.push({ kind: 'wrap', item, plugin, current: false });
					else if (single && kinds[0] === 'blocks' && (single.blocks ?? []).every((s) => acceptsId(plugin.accepts, s.type)))
						out.push({ kind: 'retype', item, plugin, current });
				} else if (plugin.content === 'none' && known && sel.every(emptyOrNone)) {
					out.push({ kind: 'retype', item, plugin, current });
				}
				continue;
			}
			const type = item.id.slice(MD.length) as BlockType;
			const to = BUILT_IN_CONTENT[type as Exclude<BlockType, 'plugin'>];
			if (!flat || (to === 'none' && !sel.every(emptyOrNone))) continue;
			const lossy = to === 'plain' && sel.some((b) => contentOf(b) === 'text' && formatted(b.html));
			out.push({ kind: 'type', item, type, current: single?.type === type, lossy });
		}
		const acts: TurnOption[] = [{ kind: 'duplicate' }];
		// Moving without dragging (touch, keyboard).
		const at = value.findIndex((b) => selSet.has(b.id));
		const end = value.length - 1 - [...value].reverse().findIndex((b) => selSet.has(b.id));
		if (at > 0) acts.push({ kind: 'up' });
		if (end < value.length - 1) acts.push({ kind: 'down' });
		if (known && kinds.includes('blocks')) acts.push({ kind: 'unwrap' });
		acts.push({ kind: 'delete' });
		return { types: out, acts };
	});
	/** The rows of the turn-into menu. */
	const turnOptions = $derived(menuSets.types);

	$effect(() => {
		if (!selA) turn = null;
	});

	function applyTurn(n: number) {
		const opt = turnOptions[n];
		turn = null;
		if (opt) applyOption(opt, selected);
	}

	function applyOption(opt: TurnOption, sel: Block[]) {
		if (opt.kind === 'duplicate') return duplicate(sel);
		if (opt.kind === 'delete') return deleteSelected();
		if (opt.kind === 'up' || opt.kind === 'down') return nudge([...selSet], opt.kind === 'up' ? -1 : 1);
		if (opt.kind === 'unwrap') return unwrap(sel);
		if (opt.kind === 'wrap') return wrap(sel, opt.plugin);
		if (opt.kind === 'retype') return mutate(() => sel.forEach((b) => toPlugin(b, opt.plugin)));
		const type = opt.type;
		mutate(() => sel.forEach((b) => toBuiltIn(b, type)));
		if (sel.length === 1 && BUILT_IN_CONTENT[type as Exclude<BlockType, 'plugin'>] !== 'none') {
			selA = selH = null;
			focusBlock(sel[0].id, 'end');
		}
	}

	function toBuiltIn(b: Block, type: BlockType) {
		const from = contentOf(b);
		const to = BUILT_IN_CONTENT[type as Exclude<BlockType, 'plugin'>];
		if (from === 'text' && to === 'plain') b.html = plainHtml(b.html);
		if (from === 'none' || to === 'none') b.html = '';
		convert(b, type);
	}

	function toPlugin(b: Block, plugin: BlockPlugin) {
		const defaults = plugin.props();
		const old = b.type === 'plugin' ? (b.props ?? {}) : {};
		b.props = Object.fromEntries(Object.entries(defaults).map(([k, v]) => [k, k in old ? old[k] : v]));
		b.type = 'plugin';
		b.plugin = plugin.type;
		fresh.add(b.id);
		b.html = '';
		delete b.checked;
		if (plugin.content === 'blocks') b.blocks ??= [{ type: 'md:p', text: '', indent: 0 }];
		else delete b.blocks;
	}

	/** Puts the selected blocks, in order and with their relative indent, into one new block of `plugin`. */
	async function wrap(sel: Block[], plugin: BlockPlugin) {
		const base = Math.min(...sel.map((b) => b.indent));
		const blocks = sel.map((b) => ({ ...($state.snapshot(toStored(b)) as StoredBlock), indent: b.indent - base }));
		const pb = newBlock('plugin', '', { plugin: plugin.type, indent: base, props: plugin.props(), blocks });
		const at = idx(sel[0].id);
		const ids = new Set(sel.map((b) => b.id));
		mutate(() => {
			const rest = value.filter((b) => !ids.has(b.id));
			value = [...rest.slice(0, at), pb, ...rest.slice(at)];
		});
		await tick();
		selectOnly(pb.id);
	}

	/** Replaces each selected nested-block block with its inner blocks; the others stay. */
	function unwrap(sel: Block[]) {
		const ids = new Set(sel.filter((b) => contentOf(b) === 'blocks').map((b) => b.id));
		mutate(() => {
			const next = value.flatMap((b) => {
				if (!ids.has(b.id)) return [b];
				return fit((b.blocks ?? []).map(blockOf)).map((k) => {
					k.indent = Math.min(MAX_INDENT, k.indent + b.indent);
					return k;
				});
			});
			value = next.length ? next : [newBlock()];
		});
		selA = selH = null;
	}

	// Looks shared by several elements (Tailwind; whole class names, so Tailwind finds them).
	/** A block's small label (its type, a code block's language). */
	const TAG =
		'max-w-[18em] overflow-hidden rounded-[5px] px-1.5 py-px font-mono text-[11px] leading-[1.5] font-medium text-ellipsis whitespace-nowrap text-muted-contrast select-none';

	const optionKey = (o: TurnOption) => ('item' in o ? o.kind + ':' + o.item.id : o.kind);
	/** The turn-into options as menu rows. */
	const turnRows = $derived(
		turnOptions.map((o, n): MenuRow => ({
			key: optionKey(o),
			...optionView(o),
			warn: 'lossy' in o && o.lossy,
			danger: o.kind === 'delete',
			current: 'current' in o && o.current,
			gap: false
		}))
	);
	function optionView(o: TurnOption): { icon: Icon; label: string; hint: string } {
		const n = selected.length;
		if (o.kind === 'delete') return { icon: Trash2, label: tr('Delete'), hint: n > 1 ? tr('{n} blocks', { n }) : tr('Remove this block') };
		if (o.kind === 'duplicate') return { icon: Copy, label: tr('Duplicate'), hint: n > 1 ? tr('{n} blocks', { n }) : '' };
		if (o.kind === 'up') return { icon: ArrowUp, label: tr('Move up'), hint: 'Ctrl+Shift+↑' };
		if (o.kind === 'down') return { icon: ArrowDown, label: tr('Move down'), hint: 'Ctrl+Shift+↓' };
		if (o.kind === 'unwrap') return { icon: Ungroup, label: tr('Unwrap'), hint: tr('Move the inner blocks out') };
		if (o.kind === 'wrap') return { icon: o.item.icon, label: o.item.label, hint: n > 1 ? tr('Put {n} blocks inside', { n }) : tr('Put inside') };
		if (o.kind === 'type' && o.lossy) return { icon: o.item.icon, label: o.item.label, hint: tr('Loses formatting') };
		return { icon: o.item.icon, label: o.item.label, hint: o.item.hint };
	}

	function onTurnKey(e: KeyboardEvent): boolean {
		if (!turn) return false;
		const turnCount = turnOptions.length;
		if (e.key === 'ArrowDown') turn.index = (turn.index + 1) % turnCount;
		else if (e.key === 'ArrowUp') turn.index = (turn.index - 1 + turnCount) % turnCount;
		else if (e.key === 'Enter') applyTurn(turn.index);
		else if (e.key === 'Escape') turn = null;
		else return false;
		e.preventDefault();
		return true;
	}

	/* ------------------------------------------------- selection across blocks */

	const sweep = createSweep({
		root: () => root,
		ownRow,
		readonly: () => readonly,
		select: (a, h) => {
			selA = a;
			selH = h;
		},
		clear: () => (selA = selH = null),
		focusRoot: () => {
			blurActive();
			root.focus({ preventScroll: true });
		}
	});

	// Removed in the middle of a sweep or of typing: no listener or timer is left behind. (An effect's cleanup, not
	// onDestroy: that also runs after server-side rendering, where there is no window.)
	$effect(() => () => {
		sweep.end();
		history.dispose();
	});

	/* ---------------------------------------------------------------- dragging */

	const drag = createDrag({
		token,
		hub,
		root: () => root,
		ownRow,
		moving: (id) => (selSet.has(id) ? value.filter((x) => selSet.has(x.id)).map((x) => x.id) : [id]),
		payload: (ids) => value.filter((x) => ids.includes(x.id)).map((x) => $state.snapshot(toStored(x)) as StoredBlock),
		remove: (ids) => mutate(() => (value = value.filter((x) => !ids.includes(x.id)).concat(value.length === ids.length ? [newBlock()] : []))),
		holds: (payload) => payload.every((s) => isMd(s) || (allowed.has(s.type) && !!pluginOf(s.type))),
		move: (ids, over, after) =>
			mutate(() => {
				const moving = value.filter((b) => ids.includes(b.id));
				const rest = value.filter((b) => !ids.includes(b.id));
				const t = rest.findIndex((b) => b.id === over) + (after ? 1 : 0);
				value = [...rest.slice(0, t), ...moving, ...rest.slice(t)];
			}),
		insert: (payload, over, after) => {
			const incoming = fit(payload.map(blockOf));
			mutate(() => insertAt(idx(over) + (after ? 1 : 0), ...incoming));
		},
		takesFiles: () => fileTakers().length > 0,
		files: (files, over, after) => void takeFiles(files, idx(over) + (after ? 1 : 0))
	});

	/** The plugins this editor offers that take files. */
	const fileTakers = () => plugins.filter((p) => p.fromFiles && allowed.has(p.type));

	/**
	 * Files pasted or dropped: the first plugin that takes them gets one block, at `at` (or in place of the empty block
	 * `empty`). False when none takes them.
	 */
	async function takeFiles(files: File[], at: number, empty?: Block): Promise<boolean> {
		for (const p of fileTakers()) {
			const props = await p.fromFiles!(files);
			if (!props) continue;
			const pb = newBlock('plugin', '', { plugin: p.type, indent: empty?.indent ?? 0, props });
			fresh.add(pb.id);
			const i = empty ? idx(empty.id) : -1;
			mutate(() => (i >= 0 ? (value = [...value.slice(0, i), pb, ...value.slice(i + 1)]) : insertAt(Math.min(at, value.length), pb)));
			await tick();
			selectOnly(pb.id);
			return true;
		}
		return false;
	}

	/* ------------------------------------------------------------------- misc */

	/** Copies of the blocks right after them (with their nested blocks), selected. */
	function duplicate(sel: Block[]) {
		if (!sel.length) return;
		const copies = sel.map((b) => blockOf($state.snapshot(toStored(b)) as StoredBlock));
		const at = idx(sel[sel.length - 1].id) + 1;
		mutate(() => insertAt(at, ...copies));
		selA = copies[0].id;
		selH = copies[copies.length - 1].id;
	}

	function tailClick() {
		const l = value[value.length - 1];
		if (l.type === 'p' && !l.html) return void focusBlock(l.id);
		const nb = newBlock();
		mutate(() => (value = [...value, nb]));
		focusBlock(nb.id);
	}

	function toggleTodo(b: Block) {
		mutate(() => (b.checked = !b.checked));
	}
</script>

<svelte:document
	onselectionchange={onSelChange}
	onmousedown={(e) => {
		const t = e.target as Element;
		// (a row that its own pick removed from the menu is not outside it)
		if (turn && t.isConnected && !t.closest('.menu.turn') && !t.closest('.grab')) turn = null;
	}}
/>

<div
	class="editor"
	class:nested
	class:oneline
	class:sweeping={sweep.sweeping}
	role="presentation"
	bind:this={root}
	tabindex="-1"
	onkeydown={onRootKey}
	oncopy={(e) => onCopy(e)}
	oncut={(e) => onCopy(e, true)}
	onpaste={onRootPaste}
	oncontextmenu={onContext}
	onmousedown={(e) => {
		// a right click keeps the selection: its block menu acts on it
		if (e.button === 2) return;
		if (selA && !(e.target as HTMLElement).closest('.grab')) selA = selH = null;
		if (!oneline) sweep.start(e);
	}}
	ondragover={drag.over}
	ondrop={drag.drop}
	ondragend={drag.end}
	ondragleave={drag.leave}
>
	{#each value as b, i (b.id)}
		<div
			class="row"
			class:selected={selSet.has(b.id)}
			class:dragging={drag.moves(b.id)}
			class:drop-before={drag.mark(b.id, false)}
			class:drop-after={drag.mark(b.id, true)}
			data-block={b.id}
			data-type={b.type}
			style:--indent={b.indent}
		>
			{#if !readonly && !oneline}
				<div class="gutter">
					<!-- The handle: a bar the full height of the block (so it shows what a drag moves), the grip icon in its
					     middle. Drag to move, click for the block menu (add above or below, turn into, duplicate, move,
					     delete; also from a right click on the block). -->
					<div class="grab">
						<button
							type="button"
							class="handle"
							draggable="true"
							tabindex="-1"
							title={tr('Drag to move, click for the block menu')}
							aria-label={tr('Block menu')}
							aria-haspopup="listbox"
							ondragstart={(e) => drag.start(e, b.id)}
							onclick={(e) => onHandleClick(e, b)}><span class="grip"><GripVertical size={16} /></span></button
						>
					</div>
				</div>
			{/if}
			<div class="body t-{b.type}">
				{#if b.type === 'hr'}
					<hr class="m-0 flex-1 border-0 border-t border-frame" />
				{:else if b.type === 'plugin'}
					{@const plugin = pluginOf(b.plugin)}
					{#if plugin}
						<div class="my-[0.35em] min-w-0 flex-1">
							{#snippet propsBar()}
								<PropsBar block={b} tag={tagOf(b)} fields={plugin.fields ?? []} {tr} {setProp} {setValue} open={fresh.has(b.id)} form={plugin.form ? pluginForm : undefined} />
							{/snippet}
							{#snippet pluginForm()}
								{@const Form = plugin.form!}
								<Form bind:props={() => b.props ?? {}, (p) => pluginChange(b, 'props', p)} {readonly} />
							{/snippet}
							<PluginHost
								{plugin}
								bind:props={() => b.props ?? {}, (p) => pluginChange(b, 'props', p)}
								bind:blocks={() => b.blocks ?? [], (v) => pluginChange(b, 'blocks', v)}
								{readonly}
								{palette}
								{plugins}
								fields={!readonly && (plugin.fields?.length || plugin.form) ? propsBar : undefined}
							/>
						</div>
					{:else}
						<div class="flex-1 rounded-lg border border-dashed border-frame px-[0.9em] py-[0.6em] text-[0.85em] text-muted-contrast">{tr('Unknown block: {type}', { type: b.plugin ?? '' })}</div>
					{/if}
				{:else}
					{#if b.type === 'ul'}
						<span class="w-[1.3em] flex-none text-center text-surface-contrast select-none" aria-hidden="true">{['•', '◦', '▪'][b.indent % 3]}</span>
					{:else if b.type === 'ol'}
						<span class="w-[1.6em] flex-none text-right text-surface-contrast tabular-nums select-none" aria-hidden="true">{nums[b.id]}.</span>
					{:else if b.type === 'todo'}
						<button
							type="button"
							class="mt-[0.3em] mr-[0.2em] ml-[0.1em] grid size-[1.1em] flex-none cursor-pointer place-items-center rounded border-[1.6px] p-0 text-white {b.checked
								? 'border-(--accent) bg-(--accent)'
								: 'border-muted-contrast bg-transparent'}"
							role="checkbox"
							aria-checked={!!b.checked}
							aria-label={tr('Done')}
							disabled={readonly}
							onmousedown={(e) => e.preventDefault()}
							onclick={() => toggleTodo(b)}
							>{#if b.checked}<Check size={12} strokeWidth={3} />{/if}</button
						>
					{:else if b.type === 'code' && !readonly}
						<div class="basis-full">
							<PropsBar block={b} tag={codeTag(b)} fields={codeFields(b)} {tr} {setProp} {setValue} />
						</div>
					{/if}
					<div
						class="ce"
						class:empty={!b.html}
						class:done={b.type === 'todo' && b.checked}
						role="textbox"
						aria-multiline="true"
						tabindex="0"
						contenteditable={readonly ? 'false' : 'true'}
						spellcheck={b.type !== 'code'}
						data-placeholder={hintFor(b.type)}
						use:rich={b.html}
						onkeydown={(e) => onKeydown(e, b)}
						onbeforeinput={onBeforeInput}
						oninput={(e) => onInput(e, b)}
						onpaste={(e) => onPaste(e, b)}
						onclick={(e) => onInlineClick(e, b)}
						onfocus={() => {
							focusedId = b.id;
							hub.active = token;
							selA = selH = null;
						}}
						onblur={() => {
							if (focusedId === b.id) focusedId = null;
							slash = null;
						}}
					>{#if ssr}{@html b.html}{/if}</div>
				{/if}
				{#if b.type === 'code' && readonly}
					<!-- read-only: the language of a code block, in its corner -->
					<!-- `badge`: a hook for the code's room beside it -->
					<div class="badge absolute top-[calc(0.15em+5px)] right-1.5 z-[2] flex items-center gap-0.5">
						<span class={TAG}>{tr('code')}</span>
						{#if b.props?.lang}<span class={TAG}>{b.props.lang}</span>{/if}
					</div>
				{:else if b.type === 'plugin' && (readonly || !(pluginOf(b.plugin)?.fields?.length || pluginOf(b.plugin)?.form))}
					<!-- readable over a map or an image -->
					<div class="absolute top-[calc(0.35em+5px)] right-1.5 z-[2] flex items-center gap-0.5 rounded-md bg-[color-mix(in_srgb,var(--color-surface,#fff)_92%,transparent)]">
						<span class={TAG}>{tagOf(b)}</span>
					</div>
				{/if}
			</div>
		</div>
	{/each}

	{#if !readonly && !oneline}
		<button type="button" class="tail block w-full cursor-text border-0 bg-transparent {nested ? 'min-h-3' : 'min-h-20'}" aria-label={tr('New block at the end')} onclick={tailClick}></button>
	{/if}

	{#if toolbar}
		<FormatBar
			x={toolbar.x}
			y={toolbar.y}
			tools={[...tools.map((t) => ({ ...t, title: tr(t.title) })), ...inlinePlugins().map((p) => ({ cmd: `inline:${p.type}`, icon: p.icon, title: tr(p.label) }))]}
			label={tr('Formatting')}
			onpick={(cmd) => fmt(cmd as Cmd)}
		/>
	{/if}

	{#if turn}
		<BlockMenu
			turn
			rows={turnRows}
			index={turn.index}
			x={turn.x}
			y={turn.y}
			up={turn.up}
			caption={tr('Turn into')}
			label={tr('Turn into')}
			onpick={applyTurn}
			onhover={(n) => turn && (turn.index = n)}
		/>
	{/if}

	{#if slash && filtered.length}
		<BlockMenu
			rows={filtered.map((it) => ({ key: it.id, icon: it.icon, label: it.label, hint: it.hint }))}
			index={slash.index}
			x={slash.x}
			y={slash.y}
			up={slash.up}
			label={tr('Block type')}
			onpick={(n) => applySlash(filtered[n])}
			onhover={(n) => slash && (slash.index = n)}
		/>
	{/if}
</div>

<!-- the popups of this editor and the ones nested in it -->
{#if !nested}<div class="contents" use:portal><PopupContainer /></div>{/if}

<style lang="scss">
	// What utility classes do not express: the theme variables, the row's states driving its handle, the drop
	// lines, the text field (placeholder, its inline code and links) and the type of each block.
	$mono: ui-monospace, SFMono-Regular, Menlo, monospace;
	$faint: rgba(120, 120, 140, 0.06);
	// Always shown: the bar of every block, very faint, so the extent of each block is visible while editing.
	$bar: rgba(120, 120, 140, 0.045);
	// The handles' gutter (inside the editor's box): the 20px bar, the 2px gap and the row's 8px reach.
	$gutter: 30px;

	.editor {
		--fg: var(--color-surface-contrast, #1d1d1f);
		--muted: var(--color-muted-contrast, #a0a0a8);
		// The theme's accent (blue without a theme); the selection is a tint of it.
		--accent: var(--color-accent, #3b82f6);
		--sel: color-mix(in srgb, var(--accent) 14%, transparent);
		--surface: var(--color-surface, #fff);
		--border: var(--color-frame, #e5e5ea);
		--code-bg: rgba(120, 120, 140, 0.14);
		position: relative;
		outline: none;
		color: var(--fg);
		// The page's typeface, so the editor reads like the preview beside it; its own size.
		font-size: 17px;
		line-height: 1.65;
		padding-bottom: 6rem;
		// The gutter of the block handles is part of the editor's box (also read-only, so the text does not move
		// when that changes), so nothing sticks out on the left, and a nested editor keeps its handles inside its frame.
		padding-left: $gutter;

		// While sweeping over whole blocks, the browser must not keep extending its own text selection.
		&.sweeping,
		&.sweeping :global(*) {
			user-select: none;
		}
		&.nested {
			font-size: 1em;
			padding-bottom: 0;
		}
		// One line: no room below for a next block.
		&.oneline {
			padding-bottom: 0;
			padding-left: 0;
		}
	}

	.row {
		position: relative;
		display: flex;
		border-radius: 6px;
		margin: 0 -8px;
		padding: 0 8px;

		&.selected {
			background: var(--sel);
		}
		&.dragging {
			opacity: 0.35;
		}
		&.drop-before::before,
		&.drop-after::after {
			content: '';
			position: absolute;
			left: 8px;
			right: 8px;
			height: 3px;
			border-radius: 2px;
			background: var(--accent);
			z-index: 2;
		}
		&.drop-before::before {
			top: -2px;
		}
		&.drop-after::after {
			bottom: -2px;
		}

		// Every bar shows very faintly; the mouse: a stronger fill with the block's hover, stronger still on the bar
		// (and while dragging). The block with the typing caret (or the selected one): a thin frame as well (inset, so
		// nothing moves).
		&:hover > .gutter .handle {
			background: rgba(120, 120, 140, 0.1);
		}
		&:focus-within > .gutter .handle,
		&.selected > .gutter .handle {
			box-shadow: inset 0 0 0 1px rgba(120, 120, 140, 0.22);
		}
		// With the caret it breathes gently, like the caret blinks; only the innermost block (not the box around it).
		&:focus-within:not(:has(.row:focus-within)) > .gutter .handle {
			animation: caret-pulse 1.1s ease-in-out infinite alternate;

			@media (prefers-reduced-motion: reduce) {
				animation: none;
			}
		}
		&:hover > .gutter .grip,
		&:focus-within > .gutter .grip,
		&.selected > .gutter .grip {
			opacity: 1;
		}
		> .gutter .handle:hover,
		&.dragging > .gutter .handle {
			background: var(--code-bg);
		}
	}

	@keyframes caret-pulse {
		from {
			box-shadow: inset 0 0 0 1px $faint;
		}
		to {
			box-shadow: inset 0 0 0 1px rgba(120, 120, 140, 0.3);
		}
	}

	// 1px short at both ends, so the bars of neighbouring blocks do not touch.
	.gutter {
		position: absolute;
		left: -22px;
		top: 1px;
		bottom: 1px;
		width: 20px;
	}
	.handle {
		width: 100%;
		height: 100%;
		padding: 0;
		border: 0;
		background: $bar;
		font: inherit;
		display: flex;
		align-items: center;
		justify-content: center;
		user-select: none;
		color: var(--muted);
		border-radius: 4px;
		cursor: grab;
		transition:
			background 0.12s,
			box-shadow 0.12s;
	}
	// The grip icon shows with the block's hover, caret or selection.
	.grip {
		width: 20px;
		height: 20px;
		display: flex;
		align-items: center;
		justify-content: center;
		opacity: 0;
		transition: opacity 0.12s;
	}
	.grab {
		position: relative;
		height: 100%;
	}

	.body {
		flex: 1;
		min-width: 0;
		display: flex;
		align-items: flex-start;
		gap: 0.5em;
		padding: 0.15em 0;
		margin-left: calc(var(--indent, 0) * 1.7em);
	}

	// The text of a block.
	.ce {
		flex: 1;
		min-width: 0;
		min-height: 1.65em;
		outline: none;
		white-space: pre-wrap;
		word-break: break-word;
		caret-color: var(--accent);

		&.empty::before {
			content: attr(data-placeholder);
			color: var(--muted);
			pointer-events: none;
		}
		&.done {
			color: var(--muted);
			text-decoration: line-through;
		}
		:global(code) {
			background: var(--code-bg);
			padding: 0.1em 0.35em;
			border-radius: 4px;
			font: 0.88em $mono;
		}
		:global(a) {
			color: var(--accent);
			text-decoration: underline;
		}
	}
	// Plain text and list items show their hint only with the caret.
	.t-p,
	.t-ul,
	.t-ol {
		.ce.empty:not(:focus)::before {
			content: '';
		}
	}

	// Headings: size, weight and the room above.
	@each $level, $size, $weight, $height, $above in (1, 2em, 700, 1.25, 0.6em), (2, 1.5em, 650, 1.3, 0.45em), (3, 1.2em, 600, 1.4, 0.3em),
		(4, 1.05em, 600, 1.45, 0.25em), (5, 0.95em, 600, 1.5, 0.2em), (6, 0.85em, 600, 1.5, 0.2em)
	{
		.t-h#{$level} {
			padding-top: $above;

			.ce {
				font-size: $size;
				font-weight: $weight;
				line-height: $height;
			}
		}
	}
	.t-h6 .ce {
		letter-spacing: 0.04em;
		text-transform: uppercase;
	}

	.t-quote .ce {
		border-left: 3px solid var(--fg);
		padding-left: 0.9em;
		font-style: italic;
	}

	.t-plugin {
		position: relative;
	}
	// The fields bar on its own row above the code; the code beside a read-only badge keeps room for it.
	.t-code {
		position: relative;
		flex-wrap: wrap;
		row-gap: 0;

		.ce {
			flex-basis: 100%;
			background: var(--code-bg);
			border-radius: 8px;
			padding: 0.7em 0.9em;
			font: 0.88em/1.6 $mono;
			white-space: pre-wrap;
		}
		&:has(> .badge) .ce {
			padding-right: 7.5em;
		}
	}

	.t-hr {
		padding: 0.6em 0;
	}
</style>
