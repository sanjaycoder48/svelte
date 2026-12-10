<script lang="ts">
	let n = $state(0);
</script>
<div>
    <button onclick={() => n++}>Increase</button>
    <p>{n}</p>
    <button onclick={() => n--}>Decrease</button>
    <p>after decrease: {n}</p>
</div>
