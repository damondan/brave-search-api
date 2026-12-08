<script lang="ts">
	import SearchComponent from '$lib/components/SearchComponent.svelte';
	import SearchParams from '$lib/components/SearchParamsLtSlide.svelte';
	import SearchDomain from '$lib/components/SearchDomainRtSlide.svelte';
	import VideoResultsPage from '$lib/components/VideoResultsPage.svelte';
	import { videoResults } from '$lib/stores/searchResultsStore';
	import type {} from '$lib/types/braveInterfaces';
	import type { VideosResult } from '$lib/types/videoResultsInterface';
	import { save } from '@tauri-apps/plugin-dialog';
	import { homeDir, join } from '@tauri-apps/api/path';
	import { writeTextFile, mkdir } from '@tauri-apps/plugin-fs';
	import { searchQueryWritable } from '$lib/stores/searchTabParamsStore';
	import { get } from 'svelte/store';
	import { videosSelectionState } from '$lib/stores/state.svelte';

	const searchType = 'videos' as const;

	let leftOpen = $state(false);
	let isLoading = $state(false);
	let rightOpen = $state(false);
	let folderName = $state('');

	function leftSidebar() {
		leftOpen = !leftOpen;
	}

	function rightSidebar() {
		rightOpen = !rightOpen;
	}

	// handleSearchResults(results: BraveSearchResponse | string): void
	function handleSearchResults(results: VideosResult[] | string) {
		if (typeof results === 'string') return;
		//const theResults = parseSearchResponse(results);
		//videoResults.set(theResults.videos);
		videoResults.set(results);
	}

	function toggleSelection(vid: VideosResult) {
		const exists = videosSelectionState.selectedVideosResults.find((r) => r.url == vid.url);
		if (exists) {
			videosSelectionState.selectedVideosResults = videosSelectionState.selectedVideosResults.filter((r) => r.url != vid.url);
		} else {
			videosSelectionState.selectedVideosResults = [...videosSelectionState.selectedVideosResults, vid];
		}
	}

	async function downloadResults() {
		let query = get(searchQueryWritable);

		if (videosSelectionState.selectedVideosResults.length === 0) return;

		const folderMatch = query.match(/^\*\/([^ ]+)\s*(.*)$/);
		const downloadFolder = folderName.trim() || (folderMatch?.[1] ?? '');
		if (
			downloadFolder === '.' ||
			downloadFolder === '..' ||
			/[<>:"/\\|?*]/.test(downloadFolder) ||
			Array.from(downloadFolder).some((character) => character.charCodeAt(0) < 32)
		) {
			alert('Enter a single folder name, such as history.');
			return;
		}

		const cleanQuery = folderMatch ? folderMatch[2] || 'search-results' : query;
		const sanitizedQuery = cleanQuery.replace(/[<>:"/\\|?*\s]+/g, '-').toLowerCase();

		const content = videosSelectionState.selectedVideosResults
			.map((vid, i) => {
				let text = `${i + 1}. ${vid.title}\n`;
				text += `   ${vid.description}\n`;
				text += `   URL: ${vid.url}\n`;

				text += `\n`;
				return text;
			})
			.join('\n');

		const home = await homeDir();

		let baseDir = await join(home, 'Media', 'braveSearchApi', 'Videos');

		if (downloadFolder) {
			baseDir = await join(baseDir, downloadFolder);
		}

		await mkdir(baseDir, { recursive: true });

		const defaultPath = await join(baseDir, `${sanitizedQuery}-vid.txt`);

		const filePath = await save({
			filters: [{ name: 'Text', extensions: ['txt'] }],
			defaultPath
		});

		if (filePath) {
			await writeTextFile(filePath, content);
		}

		videosSelectionState.selectedVideosResults = [];
	}

	// handleLoadingChange(loading: boolean): void
	function handleLoadingChange(loading: boolean): void {
		isLoading = loading;
	}

	function placementVoid() {
		return;
	}
</script>

<div class="flex flex-col">
	<div class="flex-row">
		<button
			class="download-button self-start text-lg text-purple-300 hover:text-purple-600 mr-10"
			onclick={downloadResults}
			>Download
		</button>
		<input
			id="folderName"
			type="text"
			aria-label="Folder Name"
			placeholder="Folder Name"
			bind:value={folderName}
			class="rounded border-2 border-gray-300 p-2 w-48 h-12 placeholder:text-gray-300 placeholder:text-xl text-black"
		/>
	</div>
	<SearchComponent
		{searchType}
		onsearchWebResults={placementVoid}
		onsearchNewsResults={placementVoid}
		onsearchVidsResults={handleSearchResults}
		onsearchImagesResults={placementVoid}
		onloadingChange={handleLoadingChange}
	/>

	<div class="flex flex-1">
		<!-- Left Sidebar + Toggle -->
		<div class="mr-1 flex h-screen">
			<!-- Collapsible content -->
			<div
				class="h-full overflow-hidden bg-gray-800 transition-all duration-300
			{leftOpen ? 'w-48' : 'w-0'}"
			>
				<div class="w-48 p-1">
					<!-- Sidebar content here -->
					<SearchParams {searchType} />
				</div>
			</div>

			<!-- Toggle button (always visible) -->
			<button
				class="flex w-6 cursor-pointer items-center justify-center bg-gray-700 text-white hover:bg-gray-600"
				onclick={leftSidebar}
			>
				{leftOpen ? '◀' : '▶'}
			</button>
		</div>

		<!-- Main Content -->
		<div class="flex-1 overflow-y-auto">
			{#if isLoading}
				<div class="spinner-overlay tw-spinner-overlay">
					<div class="spinner custom-spinner"></div>
				</div>
			{/if}

			<VideoResultsPage
				results={$videoResults}
				onToggleSelection={toggleSelection}
			/>
		</div>

		<!-- Right Sidebar -->
		<!-- Right Sidebar + Toggle -->
		<div class="ml-auto flex h-screen">
			<!-- Collapsible content -->
			<div
				class="h-full overflow-hidden bg-gray-200 transition-all duration-300
			{rightOpen ? 'w-68' : 'w-0'}"
			>
				<div class="w-68 p-1">
					<!-- Sidebar content here -->
					<SearchDomain />
				</div>
			</div>

			<!-- Toggle button (always visible) -->
			<button
				class="flex w-6 cursor-pointer items-center justify-center bg-gray-700 text-white hover:bg-gray-600"
				onclick={rightSidebar}
			>
				{rightOpen ? '▶' : '◀'}
			</button>
		</div>
	</div>
</div>
