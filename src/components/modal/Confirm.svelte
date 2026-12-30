<script lang="ts">
	import { onMount } from "svelte";

	export let cb: (didClickYes: boolean) => void;
	export let title: string;
	export let message: string;

	let modalEl: HTMLDivElement | null = null;

	const clickHandler = (isYes: boolean) => {
		return (e) => {
			e.preventDefault();
			cb(isYes);
		};
	};

	onMount(() => {
		setTimeout(() => {
			modalEl?.scrollIntoView({ behavior: "smooth", block: "center", inline: "nearest" });
			modalEl?.focus();
		}, 0);
	});
</script>

<div class="bg">
	<div class="row modalthing">
		<div class="col-12">
			<div class="card" bind:this={modalEl} tabindex="-1">
				<div class="card-body">
					<h1>{title}</h1>
					<p>{message}</p>
					<div class="btn-group">
						<button class="btn btn-success" on:click={clickHandler(true)}>Yes</button>
						<button class="btn btn-danger" on:click={clickHandler(false)}>No</button>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>