<script lang="ts">
	import type { ProjectItem } from '#lib/data/profile.js';

	interface Props {
		projects: ProjectItem[];
	}

	let { projects }: Props = $props();

	let selectedLanguage = $state('ALL');
	let expandedId = $state<string | null>(null);

	let languages = $derived([
		'ALL',
		...Array.from(new Set(projects.map((project) => project.language)))
	]);

	let visibleProjects = $derived(
		selectedLanguage === 'ALL'
			? projects
			: projects.filter((project) => project.language === selectedLanguage)
	);

	function toggleExpand(id: string) {
		expandedId = expandedId === id ? null : id;
	}
</script>

<section id="projects" class="projects" aria-labelledby="projects-heading">
	<div class="projects__header">
		<div class="projects__header-inner">
			<div>
				<p class="projects__kicker">01 // ARCHIVE</p>
				<h2 id="projects-heading" class="projects__heading">Selected Works</h2>
			</div>

			<div class="filter-rail" role="tablist" aria-label="Projekte nach Sprache filtern">
				{#each languages as lang (lang)}
					<button
						type="button"
						role="tab"
						aria-selected={selectedLanguage === lang}
						class={['filter-btn', selectedLanguage === lang && 'is-active']}
						onclick={() => {
							selectedLanguage = lang;
							expandedId = null;
						}}
					>
						{lang.toUpperCase()}
						{#if lang === 'ALL'}
							[{String(projects.length).padStart(2, '0')}]
						{/if}
					</button>
				{/each}
			</div>
		</div>
	</div>

	<div class="projects__body">
		<div class="project-grid">
			{#each visibleProjects as project (project.id)}
				{@const isOpen = expandedId === project.id}
				{@const hostLabel = (project.host ?? 'GitHub').toUpperCase()}
				<article class={['project-card', isOpen && 'is-open']}>
					<div class="project-card__top">
						<span class="project-card__index">{project.index} // {project.year}</span>
						<span class="project-card__lang">{project.language}</span>
					</div>

					<div class="project-card__content">
						<p class="project-card__cat">{project.category}</p>
						<h3 class="project-card__title">
							<a
								class="project-card__title-link"
								href={project.repoUrl}
								target="_blank"
								rel="external noreferrer"
							>
								{project.title}
							</a>
						</h3>
						<p class="project-card__desc">{project.description}</p>
					</div>

					<ul class="stack-list" aria-label="Technologien">
						{#each project.techStack as tech (tech)}
							<li>{tech}</li>
						{/each}
					</ul>

					{#if isOpen}
						<div class="project-card__details">
							<p class="details-label">ARCHITECTURE & FOCUS</p>
							<p class="details-text">{project.architectureNote}</p>
						</div>
					{/if}

					<div class="project-card__footer">
						<button
							type="button"
							class="card-btn"
							aria-expanded={isOpen}
							onclick={() => toggleExpand(project.id)}
						>
							{isOpen ? 'DETAILS −' : 'DETAILS +'}
						</button>

						<div class="project-card__links">
							{#if project.liveUrl}
								<a
									class="card-link"
									href={project.liveUrl}
									target="_blank"
									rel="external noreferrer"
								>
									LIVE ↗
								</a>
							{/if}
							<a
								class="card-link card-link--primary"
								href={project.repoUrl}
								target="_blank"
								rel="external noreferrer"
							>
								{hostLabel} ↗
							</a>
						</div>
					</div>
				</article>
			{/each}
		</div>
	</div>
</section>

<style lang="scss">
	@use 'variables' as *;
	@use 'mixins' as *;

	.projects {
		padding-top: 4rem;

		@include respond-to(md) {
			padding-top: 5.5rem;
		}
	}

	.projects__header {
		border-bottom: $hairline solid var(--line);
		padding-bottom: 2rem;
	}

	.projects__header-inner {
		@include container;
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
		justify-content: space-between;

		@include respond-to(md) {
			flex-direction: row;
			align-items: flex-end;
		}
	}

	.projects__kicker {
		@include mono-label;
		color: var(--fg-muted);
		margin-bottom: 0.5rem;
	}

	.projects__heading {
		font-family: $font-serif;
		font-style: italic;
		font-weight: 400;
		font-size: clamp(2.4rem, 5vw, 4rem);
		line-height: 0.98;
		letter-spacing: -0.02em;
	}

	.filter-rail {
		display: flex;
		flex-wrap: wrap;
		gap: 0.35rem;
	}

	.filter-btn {
		@include mono-label;
		@include focus-ring;
		padding: 0.42rem 0.72rem;
		border: $hairline solid var(--line);
		color: var(--fg-muted);
		transition:
			background-color $transition-fast,
			color $transition-fast,
			border-color $transition-fast;

		&:hover {
			background: var(--bg-elevated);
			border-color: var(--line-strong);
			color: var(--fg);
		}
	}

	.filter-btn.is-active {
		background: var(--bg-elevated);
		color: var(--fg);
		border-color: var(--fg);
	}

	.projects__body {
		@include container;
		padding-top: 2rem;

		@include respond-to(md) {
			padding-top: 2.5rem;
		}
	}

	.project-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: 1rem;
		align-items: stretch;

		@include respond-to(sm) {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			gap: 1.15rem;
		}

		@include respond-to(lg) {
			grid-template-columns: repeat(3, minmax(0, 1fr));
			gap: 1.25rem;
		}
	}

	.project-card {
		display: flex;
		flex-direction: column;
		gap: 1.1rem;
		padding: 1.35rem;
		background: transparent;
		border: $hairline solid var(--line);
		transition:
			background-color $transition-base,
			border-color $transition-base,
			box-shadow $transition-base,
			transform $transition-base;

		&:hover {
			background: var(--bg-elevated);
			border-color: var(--line-strong);
			box-shadow: var(--card-shadow-hover);
			transform: translateY(-2px);

			.project-card__index {
				color: var(--fg);
			}
		}

		&.is-open {
			background: var(--bg-elevated);
			border-color: var(--line-strong);
			box-shadow: var(--card-shadow-hover);
		}
	}

	.project-card__top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		padding-bottom: 0.85rem;
		border-bottom: $hairline solid var(--line);
	}

	.project-card__index {
		@include mono-label;
		color: var(--fg-muted);
		transition: color $transition-fast;
	}

	.project-card__lang {
		@include mono-label;
		font-size: 0.66rem;
		color: var(--fg-muted);
		padding: 0.2rem 0.5rem;
		border: $hairline solid var(--line);
	}

	.project-card__content {
		display: flex;
		flex-direction: column;
		gap: 0.45rem;
	}

	.project-card__cat {
		@include mono-label;
		font-size: 0.68rem;
		color: var(--fg-subtle);
	}

	.project-card__title {
		font-size: clamp(1.18rem, 1.6vw, 1.38rem);
		font-weight: 600;
		letter-spacing: -0.02em;
		line-height: 1.2;
		word-break: break-word;
	}

	.project-card__title-link {
		@include focus-ring;
		display: inline-block;
		transition: opacity $transition-fast;

		&:hover {
			text-decoration: underline;
			text-underline-offset: 4px;
			text-decoration-thickness: 1px;
		}
	}

	.project-card__desc {
		font-size: 0.9rem;
		line-height: 1.55;
		color: var(--fg-muted);
	}

	.stack-list {
		list-style: none;
		display: flex;
		flex-wrap: wrap;
		gap: 0.35rem;

		li {
			@include mono-label;
			font-size: 0.65rem;
			color: var(--fg-muted);
			padding: 0.22rem 0.48rem;
			border: $hairline solid var(--line);
		}
	}

	.project-card__details {
		padding-top: 0.95rem;
		border-top: $hairline dashed var(--line);
		display: flex;
		flex-direction: column;
		gap: 0.4rem;
	}

	.details-label {
		@include mono-label;
		font-size: 0.66rem;
		color: var(--fg-subtle);
	}

	.details-text {
		font-size: 0.87rem;
		line-height: 1.55;
		color: var(--fg-muted);
	}

	.project-card__footer {
		margin-top: auto;
		padding-top: 0.95rem;
		border-top: $hairline solid var(--line);
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
	}

	.card-btn {
		@include mono-label;
		@include focus-ring;
		font-size: 0.68rem;
		color: var(--fg-muted);
		padding: 0.35rem 0.55rem;
		border: $hairline solid transparent;
		margin-left: -0.55rem;
		transition:
			color $transition-fast,
			border-color $transition-fast,
			background-color $transition-fast;

		&:hover {
			color: var(--fg);
			border-color: var(--line);
		}
	}

	.project-card__links {
		display: flex;
		align-items: center;
		gap: 0.4rem;
	}

	.card-link {
		@include mono-label;
		@include focus-ring;
		font-size: 0.68rem;
		color: var(--fg-muted);
		padding: 0.38rem 0.65rem;
		border: $hairline solid var(--line);
		white-space: nowrap;
		transition:
			color $transition-fast,
			border-color $transition-fast,
			background-color $transition-fast;

		&:hover {
			color: var(--fg);
			border-color: var(--line-strong);
			background: var(--bg);
		}
	}

	.card-link--primary {
		color: var(--fg);
	}
</style>
