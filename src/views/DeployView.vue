<template>
	<div id="deployView" class="content-container">
		<section id="deploy" class="section-container">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/squad.svg" alt="" />
				<h1>DEPLOY</h1>
			</div>
			<div class="section-content-container">
				<div class="deploy-content">
					<div class="deploy-record">
						<div class="deploy-eyebrow">UNION ADMINISTRATIVE // TRANSIT CONTROL</div>
						<div class="deploy-record-heading">
							<div>
								<div class="deploy-label">DEPLOYMENT ROUTE</div>
								<h2>CHARLIE SESSION RELAY</h2>
							</div>
							<div class="deploy-stamp">RM-4<br />ACCESS</div>
						</div>
						<div class="deploy-readouts">
							<div>
								<span>RELAY STATUS</span>
								<strong class="deploy-online">ONLINE</strong>
							</div>
							<div>
								<span>SESSION NODE</span>
								<strong>CHARLIE</strong>
							</div>
							<div>
								<span>ACCESS CLASS</span>
								<strong>AUTHORIZED CREW</strong>
							</div>
						</div>
						<p class="deploy-copy">
							OMNINET LINK VERIFIED // PROCEED TO SIMULATION SPACE
						</p>
					</div>
					<a
						class="deploy-button clipped-bottom-right"
						href="https://foundry.iacv.club/charlie/game"
						target="_blank"
						rel="noopener noreferrer"
					>
						ENTER SIMULATION?
					</a>
					<p class="deploy-notice">
						INTERNAL SYSTEM // UNION AUTHORIZED PERSONNEL ONLY // UNAUTHORIZED ACCESS IS A VIOLATION OF UNION REGULATIONS
					</p>
				</div>
			</div>
		</section>
	</div>
</template>

<style scoped>
#deploy.section-container {
	width: 1000px;
	height: 500px;
}

.deploy-content {
	display: flex;
	min-height: 100%;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	gap: 1.25rem;
	padding: 2rem;
	text-align: center;
}

.deploy-record {
	width: min(100%, 700px);
	padding: 1.5rem 1.75rem;
	border: 1px solid rgba(255, 185, 0, 0.55);
	background: rgba(0, 0, 0, 0.2);
	text-align: left;
}

.deploy-eyebrow,
.deploy-label,
.deploy-readouts span {
	font-family: "Roboto", sans-serif;
	font-size: 0.7rem;
	font-weight: 700;
	letter-spacing: 0.12em;
}

.deploy-eyebrow,
.deploy-label {
	color: var(--primary-color);
}

.deploy-record-heading {
	display: flex;
	align-items: center;
	justify-content: space-between;
	gap: 1rem;
	margin-top: 1rem;
}

.deploy-record-heading h2 {
	margin: 0.25rem 0 0;
	color: var(--text-location);
	font-family: "Big Shoulders Display", cursive;
	font-size: 2rem;
	letter-spacing: 0.06em;
}

.deploy-stamp {
	padding: 0.45rem 0.65rem;
	border: 1px solid var(--primary-color);
	color: var(--primary-color);
	font-family: "Roboto", sans-serif;
	font-size: 0.65rem;
	font-weight: 700;
	letter-spacing: 0.08em;
	line-height: 1.4;
	text-align: center;
}

.deploy-readouts {
	display: grid;
	grid-template-columns: repeat(3, minmax(0, 1fr));
	gap: 1rem;
	margin-top: 1.25rem;
	padding: 0.9rem 0;
	border-top: 1px solid rgba(255, 255, 255, 0.15);
	border-bottom: 1px solid rgba(255, 255, 255, 0.15);
}

.deploy-readouts div {
	display: flex;
	flex-direction: column;
	gap: 0.35rem;
}

.deploy-readouts span {
	color: rgba(255, 255, 255, 0.55);
}

.deploy-readouts strong {
	color: var(--text-location);
	font-family: "Roboto", sans-serif;
	font-size: 0.75rem;
	letter-spacing: 0.04em;
}

.deploy-readouts .deploy-online {
	color:rgb(0,128,0);
}

.deploy-copy,
.deploy-notice {
	color:rgb(0,128,0);
	font-size: 0.85rem;
	line-height: 1.5;
}

.deploy-copy {
	margin: 1rem 0 0;
}

.deploy-notice {
	margin: 0;
	color: rgba(255, 255, 255, 0.55);
	font-family: "Roboto", sans-serif;
	font-size: 0.7rem;
	letter-spacing: 0.04em;
}

.deploy-button {
	display: inline-flex;
	min-width: 220px;
	min-height: 64px;
	align-items: center;
	justify-content: center;
	padding: 0.75rem 1.5rem;
	background: var(--primary-color);
	color: var(--text-headers);
	font-family: "Big Shoulders Display", cursive;
	font-size: 1.5rem;
	font-weight: 800;
	letter-spacing: 0.1em;
	text-decoration: none;
	transition: background-color 0.2s ease-in-out;
}

.deploy-button:hover,
.deploy-button:focus-visible {
	background-color: var(--highlight-hover);
}

.deploy-button:focus-visible {
	outline: 2px solid var(--primary-color);
	outline-offset: 3px;
}

@media (max-width: 700px) {
	#deploy.section-container {
		width: calc(100vw - 150px);
	}

	.deploy-content {
		padding: 1rem;
	}

	.deploy-record {
		padding: 1rem;
	}

	.deploy-readouts {
		grid-template-columns: 1fr;
		gap: 0.75rem;
	}
}
</style>