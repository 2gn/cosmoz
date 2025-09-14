<script lang="ts">
	let selected_materials = $state([]);
	
</script>
<div class="horizontal">
	<div>
		<div class="materials-view">
			<input class="material-input" type="text" id="material-input" name="material-input" />
			<div>
				選択された教科: {selected_materials.length}
			</div>
			<div class="material">
				<div class="title">
					ハードウェア基礎
				</div>
				電子情報システム学科・月曜1限
				<button onclick={() => selected_materials.push("ハードウェア基礎")} class="button-add">この教科を追加</button>
			</div>
			<div class="material">
				<div class="title">
					物理学実験
				</div>
					情報工学科・火曜3,4限
				<button onclick={() => selected_materials.push("物理学実験")} class="button-add">この教科を追加</button>
			</div>
		</div>
	</div>
	<div class="added-materials">

		追加された教科

		{#each selected_materials as material}
			<div class="material-in-cart">
				{material}
			</div>
		{/each}

	</div>
</div>
<style>

	.added-materials {
		height: 500px;
		overflow: auto;
		
	}
	.material {
		background-color: white;
		padding: 20px;
		border-radius: 10px;
		margin: 10px;
	}

	.material-in-cart {
		background-color: white;
		padding: 20px;
		margin: 10px;
		border-radius: 10px;
	}

	.button-add {
		background-color: blue;
		color: white;
		padding: 10px;
		margin: 5px;
		border-radius: 10px;
	}

	.button-add:hover {
		background-color: lightblue;
	}

	.title {
		font-weight: bold;
	}

	.material-input {
		background-color: white;
		padding: 10px;
		margin: 5px;
		border-radius: 10px;
	}

	.horizontal > div {
		display: inline-block;
	}

	
</style>
