<script lang="ts">
	import { onMount } from 'svelte';
	import { supabase } from '$lib/supabase';

	type Status = 'MET' | 'NOT MET' | 'MISSING EVIDENCE';

	let signedIn = $state(false);
	let email = $state('');
	let password = $state('');
	let authError = $state('');
	let signingIn = $state(false);
	let replySent = $state(false);
	let priorTherapyEvidence = $state(false);

	const baseCriteria: { title: string; status: Status; requirement: string; evidence: string; note: string }[] = [
		{
			title: 'Confirmed diagnosis',
			status: 'MET',
			requirement: 'Moderate to severe plaque psoriasis documented by a clinician.',
			evidence: 'Plaque psoriasis; dermatologist visit, March 12, 2026.',
			note: 'The sample record includes a clinician documented diagnosis.'
		},
		{
			title: 'Disease severity',
			status: 'MET',
			requirement: 'At least 10% body surface area affected or a PASI score of 10 or higher.',
			evidence: 'Body surface area affected: 14%.',
			note: 'The recorded affected area is above the sample policy threshold.'
		},
		{
			title: 'Inadequate response to topical therapy',
			status: 'MET',
			requirement: 'A documented trial of a prescription topical treatment for at least 8 weeks.',
			evidence: 'Topical corticosteroid used for 12 weeks; symptoms persisted.',
			note: 'The record documents a 12 week trial with an inadequate response.'
		},
		{
			title: 'Prior conventional systemic therapy',
			status: 'NOT MET',
			requirement: 'A trial of one conventional systemic treatment, unless contraindicated.',
			evidence: 'No systemic treatment trial is listed in the sample record.',
			note: 'The sample policy requires a prior trial and the record says none has occurred.'
		},
		{
			title: 'Baseline infection screening',
			status: 'MISSING EVIDENCE',
			requirement: 'Tuberculosis and hepatitis screening results documented before treatment.',
			evidence: 'No screening results found in the sample record.',
			note: 'The record does not include these results, so this criterion cannot be assessed.'
		}
	];

	let criteria = $derived(
		baseCriteria.map((item) => item.title === 'Prior conventional systemic therapy' && priorTherapyEvidence
			? {
					...item,
					status: 'MET' as const,
					evidence: 'Matched to the prior therapy note in the chat.',
				note: 'Marked MET after the prepared reply is sent.'
				}
			: item)
	);

	let counts = $derived({
		met: criteria.filter((item) => item.status === 'MET').length,
		notMet: criteria.filter((item) => item.status === 'NOT MET').length,
		missing: criteria.filter((item) => item.status === 'MISSING EVIDENCE').length
	});

	onMount(() => {
		const { data } = supabase.auth.onAuthStateChange((_event, session) => {
			signedIn = !!session;
		});

		return () => data.subscription.unsubscribe();
	});

	async function demoLogin(event: SubmitEvent) {
		event.preventDefault();
		authError = '';
		signingIn = true;

		const { error } = await supabase.auth.signInWithPassword({ email, password });
		if (error) authError = error.message;
		signingIn = false;
	}

	async function signOut() {
		await supabase.auth.signOut();
	}

	function restartChat() {
		replySent = false;
		priorTherapyEvidence = false;
	}

	function sendPrefilledReply() {
		if (replySent) return;
		replySent = true;
		priorTherapyEvidence = true;
	}
</script>

<svelte:head>
	<title>Fireball — Prior authorization review</title>
	<meta
		name="description"
		content="A sample health record compared against prior authorization criteria."
	/>
</svelte:head>

{#if !signedIn}
	<main class="login-shell">
		<div class="login-card">
			<div class="brand"><span class="brand-mark">f</span><span>fireball</span></div>
			<div class="demo-label"><span class="pulse"></span> SIGN IN</div>
			<h1>Prior authorization,<br />made clearer.</h1>
			<p class="login-copy">Sign in to review a sample patient record against medication requirements.</p>

			<form onsubmit={demoLogin}>
				<label for="email">Email address</label>
				<input id="email" type="email" bind:value={email} placeholder="you@example.com" autocomplete="email" />
				<label for="password">Password</label>
				<input
					id="password"
					type="password"
					bind:value={password}
					placeholder="Enter any password"
					autocomplete="current-password"
				/>
				{#if authError}<p class="auth-error" role="alert">{authError}</p>{/if}
				<button class="primary-button" type="submit" disabled={signingIn}>{signingIn ? 'Signing in…' : 'Sign in'} <span aria-hidden="true">→</span></button>
			</form>
			<p class="login-hint">Use an account created for this Supabase project.</p>
		</div>
		<div class="login-footer"><span class="lock-icon">⌑</span> Sample data only</div>
	</main>
{:else}
	<div class="app-shell">
		<header class="topbar">
			<div class="brand"><span class="brand-mark">f</span><span>fireball</span></div>
			<div class="topbar-right">
				<span class="demo-label"><span class="pulse"></span> SIMULATED AI</span>
				<button class="avatar" aria-label="Sign out" onclick={signOut}>D</button>
			</div>
		</header>

		<main class="workspace simulation-layout">
			<section class="chat-panel" aria-label="Case conversation">
				<header class="chat-header">
						<div><h1>Jordan's Dermavax review</h1><p>Sample case · prior authorization</p></div>
					<button class="restart-button" onclick={restartChat}><span aria-hidden="true">↻</span> Restart</button>
				</header>
				<div class="conversation">
					<div class="chat-message user-message">
						<p>Can you compare Jordan's Dermavax request with the coverage requirements?</p>
						<span class="message-attachment">▤ Denial letter</span>
					</div>
					<div class="assistant-message">
						<div class="assistant-avatar"><span class="brand-mark">f</span></div>
						<div class="assistant-body">
							<p class="assistant-intro">I checked the sample record against the sample policy. {counts.met} criteria are met; {counts.notMet + counts.missing} need follow-up.</p>
							<div class="artifact-card coverage-artifact" aria-labelledby="artifact-title">
								<div class="artifact-header">
									<div><span class="artifact-kicker">COVERAGE SNAPSHOT</span><h2 id="artifact-title">Dermavax · {criteria.length} criteria</h2></div>
									<span class="artifact-total">{counts.met} of {criteria.length} met</span>
								</div>
								<div class="artifact-summary" aria-live="polite"><span class="summary-check">✓ {counts.met} met</span><span class="summary-notmet">! {counts.notMet} not met</span><span class="summary-missing">◌ {counts.missing} missing evidence</span></div>
								<div class="artifact-criteria">
									{#each criteria as criterion}
										<details class="artifact-criterion">
											<summary class="artifact-criterion-summary">
											<div class="criterion-symbol {criterion.status.toLowerCase().replaceAll(' ', '-')}">{criterion.status === 'MET' ? '✓' : criterion.status === 'NOT MET' ? '!' : '◌'}</div>
												<h3>{criterion.title}</h3>
												<span class="compact-status {criterion.status.toLowerCase().replaceAll(' ', '-')}">{criterion.status}</span>
												<span class="disclosure-chevron" aria-hidden="true">⌄</span>
											</summary>
											<div class="artifact-criterion-body">
												<p class="artifact-requirement">{criterion.requirement}</p>
												<p class="artifact-evidence {criterion.status === 'MET' ? 'positive' : 'needs-review'}">{criterion.evidence}</p>
												<p class="artifact-explanation">{criterion.note}</p>
											</div>
										</details>
									{/each}
								</div>
								<div class="artifact-footnote">Not a coverage decision.</div>
							</div>
						</div>
					</div>
					<div class="chat-message user-message follow-up-user">
						<p>What should I add first?</p>
									<span class="message-attachment">↗ {counts.notMet + counts.missing} follow-up {counts.notMet + counts.missing === 1 ? 'item' : 'items'}</span>
					</div>
					<div class="assistant-message follow-up-assistant">
						<div class="assistant-avatar"><span class="brand-mark">f</span></div>
						<div class="assistant-body">
							<p class="assistant-intro">Start with the systemic therapy history. Send the prepared reply below and I’ll match it to the requirement.</p>
							<div class="gap-artifact" aria-live="polite">
								<div class="gap-artifact-heading"><span class="artifact-kicker">{priorTherapyEvidence ? 'MATCHED EVIDENCE' : 'EVIDENCE NEEDED'}</span><span class="compact-status {priorTherapyEvidence ? 'met' : 'not-met'}">{priorTherapyEvidence ? 'MET · MATCHED' : 'NOT MET'}</span></div>
								<h3>Prior conventional systemic therapy</h3>
								<p>{priorTherapyEvidence ? 'The treatment note in the chat matches this requirement.' : 'No prior trial appears in the sample record. A treatment history or clinician note can address this gap.'}</p>
							</div>
						</div>
					</div>
					{#if priorTherapyEvidence}
						<div class="chat-message user-message follow-up-user"><p>Here's the upload of that</p><span class="message-attachment">▤ Prior therapy note</span></div>
						<div class="assistant-message follow-up-assistant"><div class="assistant-avatar"><span class="brand-mark">f</span></div><div class="assistant-body"><p class="assistant-intro">Matched. The prior therapy note satisfies this requirement.</p><div class="reply-artifact"><span>CRITERION MATCH</span><strong>Prior conventional systemic therapy · MET</strong></div></div></div>
					{/if}
				</div>
				<div class="composer-wrap">
					<form class="composer" onsubmit={(event) => { event.preventDefault(); sendPrefilledReply(); }}>
						<div class="composer-mode"><span class="sparkle">✦</span><span>Sol 6.2</span></div>
						<input class="reply-prefill" aria-label="Prefilled reply" type="text" value="Here's the upload of that" readonly />
						<button class="send-button" type="submit" aria-label={replySent ? 'Reply matched' : 'Send prefilled reply'} disabled={replySent}>{replySent ? '✓' : '↑'}</button>
					</form>
				</div>
			</section>

			<aside class="case-sidebar" aria-label="Case summary">
				<section class="sidebar-card cases-card"><h2>Jordan's cases</h2><div class="active-case"><strong>Dermavax</strong><span>Plaque psoriasis</span></div></section>
				<section class="sidebar-card case-file">
					<h2>Case file</h2>
					<h3>Dermavax <span>(biologic)</span></h3>
					<p class="tier-label">Sample specialty medication</p>
					<div class="followup-pill">{#if counts.notMet + counts.missing === 0}All criteria addressed{:else}{counts.notMet + counts.missing} {counts.notMet + counts.missing === 1 ? 'item needs' : 'items need'} follow-up{/if}</div>
					<div class="file-field"><span>Patient</span><strong>Jordan Davis · age 42</strong></div>
					<div class="file-field"><span>Diagnosis</span><strong>Plaque psoriasis</strong></div>
					<div class="file-field"><span>PA criteria</span><strong>{counts.met} of {criteria.length} met</strong></div>
					<div class="file-field"><span>Records reviewed</span><strong>3 sample records</strong></div>
				</section>
			</aside>
		</main>
	</div>
{/if}

<style>
	:global(*) { box-sizing: border-box; }
	:global(body) { margin: 0; background: #f5f7f8; color: #172323; font-family: Inter, ui-sans-serif, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; font-size: 14px; -webkit-font-smoothing: antialiased; }
	:global(button), :global(input) { font: inherit; }
	:global(button:focus-visible), :global(input:focus-visible) { outline: 3px solid #9ae6c3; outline-offset: 2px; }
	.login-shell { min-height: 100vh; display: grid; place-content: center; justify-items: center; padding: 32px 20px; background: radial-gradient(ellipse at 50% 25%, #edf8f3 0, #f5f7f8 54%); }
	.login-card { width: min(100%, 440px); padding: 42px 44px 32px; background: #fff; border: 1px solid #e5eae8; border-radius: 18px; box-shadow: 0 20px 70px #193b2d0c; }
	.brand { display: flex; align-items: center; gap: 10px; color: #152a24; font-size: 21px; font-weight: 750; letter-spacing: -0.8px; }
	.brand-mark { width: 30px; height: 30px; display: grid; place-items: center; color: white; background: #147a54; border-radius: 9px 9px 9px 3px; font-size: 20px; font-weight: 800; line-height: 1; }
	.demo-label { display: inline-flex; align-items: center; gap: 7px; padding: 7px 10px; border-radius: 20px; color: #26674c; background: #e9f6ef; font-size: 10px; font-weight: 750; letter-spacing: .8px; }
	.login-card > .demo-label { margin-top: 42px; }
	.pulse { width: 6px; height: 6px; border-radius: 50%; background: #31a76e; box-shadow: 0 0 0 3px #31a76e20; }
	h1 { color: #172a24; letter-spacing: -1.8px; }
	.login-card h1 { margin: 18px 0 12px; font-size: 35px; line-height: 1.14; }
	.login-copy { margin: 0 0 28px; max-width: 340px; color: #697973; line-height: 1.55; }
	form { display: grid; gap: 9px; }
	form label { margin-top: 7px; color: #31423c; font-size: 12px; font-weight: 650; }
	form input { width: 100%; height: 45px; padding: 0 13px; color: #24352e; border: 1px solid #dce4e0; border-radius: 8px; background: #fff; }
	form input::placeholder { color: #a0aaa5; }
	.primary-button { height: 46px; margin-top: 14px; display: flex; align-items: center; justify-content: center; gap: 12px; border: 0; border-radius: 8px; color: #fff; background: #16764f; font-weight: 700; cursor: pointer; transition: background .15s, transform .15s; }
	.primary-button:hover { background: #105f40; transform: translateY(-1px); }
	.login-hint { margin: 17px 0 0; color: #89958f; text-align: center; font-size: 11px; }
	.login-footer { margin-top: 24px; color: #8a9690; font-size: 11px; }
	.lock-icon { margin-right: 5px; color: #49916c; font-size: 15px; vertical-align: -1px; }
	.dot-separator { padding: 0 7px; color: #a7b1ac; }
	.app-shell { min-height: 100vh; }
	.topbar { height: 66px; padding: 0 max(28px, calc((100vw - 1480px) / 2)); display: flex; align-items: center; justify-content: space-between; background: #fff; border-bottom: 1px solid #dfe6ed; }
	.topbar .brand { font-size: 19px; }
	.topbar .brand-mark { width: 29px; height: 29px; font-size: 18px; }
	.topbar-right { display: flex; align-items: center; gap: 18px; }
	.topbar-right .demo-label { color: #346348; font-size: 9px; }
	.avatar { width: 34px; height: 34px; display: grid; place-items: center; border: 1px solid #dce9e2; border-radius: 50%; background: #eaf4ee; color: #27664a; font-weight: 700; cursor: pointer; }
	.simulation-layout { width: min(100% - 44px, 1480px); margin: 25px auto; display: grid; grid-template-columns: minmax(0, 1fr) 340px; gap: 24px; align-items: start; }
	.chat-panel { min-height: calc(100vh - 116px); display: flex; flex-direction: column; overflow: hidden; border: 1px solid #dce4ed; border-radius: 17px; background: #fff; }
	.chat-header { min-height: 81px; padding: 17px 24px; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid #dfe6ed; }
	.chat-header h1 { margin: 0 0 4px; color: #33435a; font-size: 19px; font-weight: 650; letter-spacing: -.3px; }
	.chat-header p { margin: 0; color: #708096; font-size: 13px; }
	.restart-button { padding: 8px 4px 8px 12px; border: 0; color: #64758c; background: transparent; font-size: 13px; cursor: pointer; }
	.restart-button span { margin-right: 5px; font-size: 18px; vertical-align: -1px; }
	.conversation { flex: 1; padding: 24px 30px 28px; }
	.chat-message { width: fit-content; max-width: min(78%, 620px); margin-left: auto; padding: 13px 16px; border-radius: 16px 16px 4px 16px; color: #fff; background: #3268e9; }
	.chat-message p { margin: 0; font-size: 14px; line-height: 1.5; }
	.message-attachment { display: block; width: fit-content; margin-top: 9px; padding: 6px 8px; border: 1px solid #ffffff72; border-radius: 6px; color: #e5edff; font-size: 11px; }
	.assistant-message { margin-top: 20px; display: grid; grid-template-columns: 36px minmax(0, 1fr); gap: 10px; align-items: start; }
	.assistant-avatar { padding-top: 2px; }
	.assistant-avatar .brand-mark { width: 31px; height: 31px; background: #3268e9; border-radius: 9px; font-size: 19px; }
	.assistant-body { min-width: 0; padding: 13px; border: 1px solid #e1e7ee; border-radius: 5px 14px 14px; color: #46576e; background: #fff; }
	.assistant-intro { margin: 0 0 12px; font-size: 14px; line-height: 1.5; }
	.artifact-card { overflow: hidden; border: 1px solid #d7e0eb; border-radius: 11px; background: #f8fafc; }
	.artifact-header { padding: 15px 17px 13px; display: flex; align-items: center; justify-content: space-between; gap: 12px; border-bottom: 1px solid #dce4ed; }
	.artifact-kicker { color: #76869a; font-size: 10px; font-weight: 750; letter-spacing: 1px; }
	.artifact-header h2 { margin: 6px 0 0; color: #33435a; font-size: 18px; font-weight: 650; }
	.artifact-total { flex: 0 0 auto; padding: 7px 10px; border: 1px solid #a8c5ff; border-radius: 20px; color: #2251bc; background: #e8f0ff; font-size: 13px; font-weight: 700; }
	.artifact-summary { padding: 10px 17px; display: flex; flex-wrap: wrap; gap: 14px; border-bottom: 1px solid #dce4ed; background: #f2f6fa; font-size: 12px; font-weight: 650; }
	.summary-check { color: #237b54; }
	.summary-notmet { color: #b45244; }
	.summary-missing { color: #9a6a1c; }
	.artifact-criterion { border-bottom: 1px solid #dce4ed; }
	.artifact-criterion-summary { min-height: 50px; padding: 11px 17px; display: grid; grid-template-columns: 22px minmax(0, 1fr) auto 12px; gap: 10px; align-items: center; list-style: none; cursor: pointer; }
	.artifact-criterion-summary::-webkit-details-marker { display: none; }
	.artifact-criterion-summary::marker { content: ''; }
	.artifact-criterion-summary h3 { margin: 0; color: #35465e; font-size: 14px; font-weight: 700; line-height: 1.4; }
	.artifact-criterion-summary:hover { background: #f2f6fa; }
	.criterion-symbol { width: 20px; height: 20px; display: grid; place-items: center; margin-top: 1px; border: 1.5px solid currentColor; border-radius: 50%; font-size: 12px; font-weight: 700; line-height: 1; }
	.criterion-symbol.met { color: #2d70e9; }
	.criterion-symbol.not-met { color: #c26a16; border-style: dashed; }
	.criterion-symbol.missing-evidence { color: #c26a16; border-style: dashed; font-size: 10px; }
	.artifact-criterion-body { min-width: 0; }
	.compact-status { flex: 0 0 auto; color: #28724e; font-size: 11px; font-weight: 750; letter-spacing: .35px; white-space: nowrap; }
	.compact-status.not-met { color: #a64c40; }
	.compact-status.missing-evidence { color: #9a6a1c; }
	.disclosure-chevron { color: #8291a2; font-size: 14px; transition: transform .15s ease; }
	.artifact-criterion[open] .disclosure-chevron { transform: rotate(180deg); }
	.artifact-criterion-body { padding: 0 17px 13px 49px; }
	.artifact-requirement { margin: 5px 0 0; color: #63748a; font-size: 13px; line-height: 1.5; }
	.artifact-evidence { margin: 7px 0 0; color: #52647a; font-size: 13px; line-height: 1.5; }
	.artifact-evidence.needs-review { color: #a44d1a; }
	.artifact-explanation { margin: 5px 0 0; color: #68798e; font-size: 12px; line-height: 1.5; }
	.artifact-footnote { padding: 8px 12px; color: #718196; font-size: 10px; }
	.gap-artifact { padding: 11px; border: 1px solid #e5d39d; border-radius: 8px; background: #fffaf0; }
	.gap-artifact-heading { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
	.gap-artifact h3 { margin: 8px 0 5px; color: #3f4e61; font-size: 14px; line-height: 1.4; }
	.gap-artifact p { margin: 0; color: #6e7c8d; font-size: 13px; line-height: 1.45; }
	.reply-artifact { padding: 9px 10px; display: grid; gap: 4px; border: 1px solid #dce4ed; border-radius: 7px; background: #f5f8fb; }
	.reply-artifact span { color: #76869a; font-size: 9px; font-weight: 750; letter-spacing: .7px; }
	.reply-artifact strong { color: #40536c; font-size: 12px; font-weight: 650; }
	.follow-up-user { margin-top: 20px; }
	.follow-up-assistant { margin-top: 16px; }
	.composer-wrap { padding: 14px 20px 12px; border-top: 1px solid #dfe6ed; background: #fff; }
	.composer { min-height: 58px; padding: 7px 8px; display: flex; align-items: center; gap: 14px; border: 1px solid #d7e0eb; border-radius: 12px; background: #fbfcfe; }
	.composer-mode { flex: 0 0 auto; display: flex; align-items: center; gap: 7px; padding: 8px 10px; color: #4f6078; font-size: 14px; font-weight: 650; }
	.sparkle { color: #8066df; font-size: 17px; }
	.composer input { min-width: 0; flex: 1; height: 39px; padding: 0 4px; border: 0; outline: 0; color: #35465d; background: transparent; font-size: 13px; }
	.composer input[readonly] { cursor: default; }
	.composer input::placeholder { color: #8996a6; }
	.send-button { width: 37px; height: 37px; flex: 0 0 auto; border: 0; border-radius: 50%; color: #fff; background: #3268e9; font-size: 21px; line-height: 1; cursor: pointer; }
	.send-button:disabled { background: #a9b9d5; cursor: default; }
	.case-sidebar { display: grid; gap: 16px; }
	.sidebar-card { padding: 18px; border: 1px solid #dce4ed; border-radius: 15px; background: #fff; }
	.sidebar-card h2 { margin: 0 0 13px; color: #718097; font-size: 13px; font-weight: 650; }
	.active-case { padding: 13px 14px; display: grid; gap: 4px; border-radius: 11px; color: #234cae; background: #e4edff; }
	.active-case strong { font-size: 14px; }
	.active-case span { color: #64758b; font-size: 12px; }
	.case-file { padding: 20px 19px; }
	.case-file h2 { margin-bottom: 13px; }
	.case-file h3 { margin: 0 0 5px; color: #37485e; font-family: Georgia, serif; font-size: 22px; font-weight: 500; line-height: 1.25; }
	.case-file h3 span { font-size: 16px; }
	.tier-label { margin: 0 0 13px; color: #77879a; font-size: 12px; }
	.followup-pill { width: fit-content; margin-bottom: 8px; padding: 7px 10px; border: 1px solid #f0cf67; border-radius: 20px; color: #965414; background: #fffaf0; font-size: 11px; font-weight: 650; }
	.file-field { padding: 12px 0; display: grid; gap: 5px; border-bottom: 1px solid #e5ebf1; }
	.file-field span { color: #7d8ba0; font-size: 11px; }
	.file-field strong { color: #45566c; font-size: 12px; font-weight: 550; line-height: 1.35; }
	@media (max-width: 940px) {
		.simulation-layout { grid-template-columns: minmax(0, 1fr) 290px; gap: 14px; width: min(100% - 28px, 1480px); }
		.conversation { padding: 20px 17px; }
		.case-file h3 { font-size: 19px; }
	}
	@media (max-width: 720px) {
		.topbar { height: 58px; padding: 0 16px; }
		.topbar-right { gap: 10px; }
		.topbar-right .demo-label { padding: 6px 8px; font-size: 8px; letter-spacing: .4px; }
		.simulation-layout { width: min(100% - 20px, 620px); margin: 10px auto 20px; grid-template-columns: 1fr; }
		.chat-panel { min-height: calc(100vh - 78px); border-radius: 12px; }
		.chat-header { min-height: 69px; padding: 13px 14px; }
		.chat-header h1 { font-size: 16px; }
		.chat-header p { font-size: 11px; }
		.restart-button { font-size: 11px; }
		.conversation { padding: 16px 12px 20px; }
		.chat-message { max-width: 90%; }
		.assistant-message { grid-template-columns: 29px minmax(0, 1fr); gap: 8px; margin-top: 20px; }
		.assistant-avatar .brand-mark { width: 28px; height: 28px; border-radius: 8px; font-size: 17px; }
		.assistant-body { padding: 10px; }
		.assistant-intro { margin-top: 0; font-size: 13px; }
		.artifact-header { padding: 12px; }
		.artifact-header h2 { font-size: 16px; }
		.artifact-total { padding: 6px 8px; font-size: 12px; }
		.artifact-summary { padding: 9px 12px; gap: 9px; font-size: 11px; }
		.artifact-criterion-summary { min-height: 47px; padding: 9px 12px; grid-template-columns: 20px minmax(0, 1fr) auto 10px; gap: 7px; }
		.artifact-criterion-summary h3 { font-size: 13px; }
		.compact-status { font-size: 12px; }
		.artifact-criterion-body { padding: 0 12px 12px 39px; }
		.artifact-requirement, .artifact-evidence { font-size: 12px; }
		.artifact-explanation { font-size: 11px; }
		.artifact-footnote { font-size: 10px; }
		.gap-artifact { padding: 9px; }
		.gap-artifact h3 { font-size: 13px; }
		.gap-artifact p { font-size: 12px; }
		.reply-artifact strong { font-size: 12px; }
		.composer-wrap { padding: 10px; }
		.composer { gap: 5px; }
		.composer-mode { gap: 5px; padding: 7px 4px; font-size: 14px; }
		.composer input { font-size: 12px; }
		.case-sidebar { grid-template-columns: 1fr 1fr; align-items: start; }
	}
	@media (max-width: 500px) {
		.login-card { padding: 34px 25px 28px; }
		.case-sidebar { grid-template-columns: 1fr; }
		.artifact-criterion-summary { grid-template-columns: 20px minmax(0, 1fr) 10px; }
		.artifact-criterion-summary .compact-status { grid-column: 2; grid-row: 2; margin-top: -2px; }
		.disclosure-chevron { grid-column: 3; grid-row: 1 / span 2; }
		.composer { gap: 4px; }
		.composer-mode { max-width: 105px; }
	}
</style>
