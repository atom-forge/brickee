<script lang="ts">
	import { Editor, Preview, type StoredBlock } from '@atom-forge/brickee';
	import { gap } from '@atom-forge/brickee/plugins';

	const plugins = [gap];
	let value = $state<StoredBlock[]>([
		{ type: 'md:p', indent: 0, text: 'Text above the gap.' },
		{ type: 'gap', indent: 0, props: { lines: '3' } },
		{ type: 'md:p', indent: 0, text: 'Text below it. Drag the slider to change the height.' }
	]);
</script>

<div class="grid gap-6 md:grid-cols-2">
	<Editor bind:value {plugins} />
	<article class="prose prose-stone max-w-none dark:prose-invert">
		<Preview blocks={value} {plugins} />
	</article>
</div>
