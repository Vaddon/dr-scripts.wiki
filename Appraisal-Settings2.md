<html>
<body>
<!--StartFragment--><h1 data-start="0" data-end="11">Appraisal</h1>
<h2 data-start="13" data-end="27">Description</h2>
<p data-start="29" data-end="164"><code data-start="29" data-end="44">appraisal.lic</code> trains <strong data-start="52" data-end="65">Appraisal</strong> outside of combat by executing tasks defined in your <code data-start="119" data-end="139">appraisal_training</code> list from top to bottom.</p>
<p data-start="166" data-end="177">The script:</p>
<ul data-start="179" data-end="349">
<li data-start="179" data-end="215">
<p data-start="181" data-end="215">Runs each configured task in order</p>
</li>
<li data-start="216" data-end="290">
<p data-start="218" data-end="290">Continues looping until Appraisal mindstate reaches approximately <strong data-start="284" data-end="290">30</strong></p>
</li>
<li data-start="291" data-end="349">
<p data-start="293" data-end="349">Exits automatically once the target mindstate is reached</p>
</li>
</ul>
<blockquote data-start="351" data-end="459">
<p data-start="353" data-end="459">If you train in combat, you can appraise during combat at 76 ranks — this is significantly more efficient.</p>
</blockquote>
<hr data-start="461" data-end="464">
<h2 data-start="466" data-end="482">Configuration</h2>
<p data-start="484" data-end="531">All settings are configured in your <code data-start="520" data-end="530">lich.yml</code>.</p>
<hr data-start="533" data-end="536">
<h2 data-start="538" data-end="557">Required Setting</h2>
<h3 data-start="559" data-end="581">appraisal_training</h3>
<p data-start="583" data-end="639">Defines which training methods to use and in what order.</p>
<pre class="overflow-visible! px-0!" data-start="641" data-end="712"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>appraisal_training:</span><br><span>- zills</span><br><span>- pouches</span><br><span>- gear</span><br><span>- bundle</span><br><span>- art</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="714" data-end="806">The script processes this list top-to-bottom and stops once Appraisal mindstate reaches ~30.</p>
<hr data-start="808" data-end="811">
<h2 data-start="813" data-end="830">Training Modes</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Mode | Description
-- | --
zills | Removes, assesses, and wears zills. Primarily useful under ~250 ranks.
pouches | Appraises gem pouches and optionally sorts them based on value and count.
gear | Appraises items managed by EquipmentManager and ensures the standard set is worn.
bundle | Performs appraise my bundle quick.
art | Calls the study-art script (Crossing art gallery route; you will move).

</div></div>
<hr data-start="2355" data-end="2358">
<h2 data-start="2360" data-end="2387">Optional Pouch Arguments</h2>
<h3 data-start="2389" data-end="2404">nonspecific</h3>
<p data-start="2406" data-end="2449">Disables reliance on <code data-start="2427" data-end="2448">gem_pouch_adjective</code>.</p>
<p data-start="2451" data-end="2483">Useful if your pouch names vary.</p>
<p data-start="2485" data-end="2493">Example:</p>
<pre class="overflow-visible! px-0!" data-start="2495" data-end="2533"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;appraisal pouches nonspecific</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="2535" data-end="2544">count</h3>
<p data-start="2546" data-end="2576">Counts gems inside each pouch.</p>
<p data-start="2578" data-end="2696">If a pouch contains fewer than <strong data-start="2609" data-end="2621">500 gems</strong>, it is treated as "not full" and moved to <code data-start="2664" data-end="2695">low_value_gem_pouch_container</code>.</p>
<p data-start="2698" data-end="2706">Example:</p>
<pre class="overflow-visible! px-0!" data-start="2708" data-end="2740"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;appraisal pouches count</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2742" data-end="2768">You may combine arguments:</p>
<pre class="overflow-visible! px-0!" data-start="2770" data-end="2814"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;appraisal pouches nonspecific count</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2816" data-end="2819">
<h2 data-start="2821" data-end="2837">Gear Training</h2>
<p data-start="2839" data-end="2857">When using <code data-start="2850" data-end="2856">gear</code>:</p>
<ul data-start="2859" data-end="2977">
<li data-start="2859" data-end="2882">
<p data-start="2861" data-end="2882">Uses EquipmentManager</p>
</li>
<li data-start="2883" data-end="2925">
<p data-start="2885" data-end="2925">Ensures your <code data-start="2898" data-end="2908">standard</code> gear set is worn</p>
</li>
<li data-start="2926" data-end="2977">
<p data-start="2928" data-end="2977">Iterates through managed items and appraises them</p>
</li>
</ul>
<p data-start="2979" data-end="3049">No additional configuration is required beyond EquipmentManager setup.</p>
<hr data-start="3051" data-end="3054">
<h2 data-start="3056" data-end="3074">Bundle Training</h2>
<p data-start="3076" data-end="3081">Runs:</p>
<pre class="overflow-visible! px-0!" data-start="3083" data-end="3115"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>appraise my bundle quick</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3117" data-end="3147">Useful filler training option.</p>
<hr data-start="3149" data-end="3152">
<h2 data-start="3154" data-end="3169">Art Training</h2>
<p data-start="3171" data-end="3196">Runs the external script:</p>
<pre class="overflow-visible! px-0!" data-start="3198" data-end="3215"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>study-art</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3217" data-end="3230">Requirements:</p>
<ul data-start="3232" data-end="3347">
<li data-start="3232" data-end="3276">
<p data-start="3234" data-end="3276">Must have the <code data-start="3248" data-end="3259">study-art</code> script installed</p>
</li>
<li data-start="3277" data-end="3314">
<p data-start="3279" data-end="3314">Uses the Crossing art gallery route</p>
</li>
<li data-start="3315" data-end="3347">
<p data-start="3317" data-end="3347">You will move during execution</p>
</li>
</ul>
<hr data-start="3349" data-end="3352">
<h2 data-start="3354" data-end="3392">Appraise Focus (Requires 200 Ranks)</h2>
<p data-start="3394" data-end="3457">You may focus Appraisal training on a specific concept or item.</p>
<h3 data-start="3459" data-end="3468">Usage</h3>
<pre class="overflow-visible! px-0!" data-start="3470" data-end="3501"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;appraisal focus &lt;item&gt;</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3503" data-end="3505">or</p>
<pre class="overflow-visible! px-0!" data-start="3507" data-end="3541"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;appraisal focus &lt;concept&gt;</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3543" data-end="3546">
<h3 data-start="3548" data-end="3570">Supported Concepts</h3>
<ul data-start="3572" data-end="3645">
<li data-start="3572" data-end="3581">
<p data-start="3574" data-end="3581">defense</p>
</li>
<li data-start="3582" data-end="3590">
<p data-start="3584" data-end="3590">arcane</p>
</li>
<li data-start="3591" data-end="3599">
<p data-start="3593" data-end="3599">recall</p>
</li>
<li data-start="3600" data-end="3607">
<p data-start="3602" data-end="3607">logic</p>
</li>
<li data-start="3608" data-end="3617">
<p data-start="3610" data-end="3617">offense</p>
</li>
<li data-start="3618" data-end="3625">
<p data-start="3620" data-end="3625">magic</p>
</li>
<li data-start="3626" data-end="3632">
<p data-start="3628" data-end="3632">khri</p>
</li>
<li data-start="3633" data-end="3645">
<p data-start="3635" data-end="3645">inner fire</p>
</li>
</ul>
<hr data-start="3647" data-end="3650">
<h3 data-start="3652" data-end="3670">Focus Behavior</h3>
<p data-start="3672" data-end="3687">If focusing on:</p>
<ul data-start="3689" data-end="3806">
<li data-start="3689" data-end="3760">
<p data-start="3691" data-end="3760"><strong data-start="3691" data-end="3699">Item</strong> → Script attempts to <code data-start="3721" data-end="3726">get</code> the item, focus it, then stow it.</p>
</li>
<li data-start="3761" data-end="3806">
<p data-start="3763" data-end="3806"><strong data-start="3763" data-end="3774">Concept</strong> → Directly focuses the concept.</p>
</li>
</ul>
<p data-start="3808" data-end="3843">After initiating focus, the script:</p>
<ul data-start="3845" data-end="3924">
<li data-start="3845" data-end="3874">
<p data-start="3847" data-end="3874">Runs <code data-start="3852" data-end="3874">appraise focus check</code></p>
</li>
<li data-start="3875" data-end="3924">
<p data-start="3877" data-end="3924">Waits for focus completion if actively training</p>
</li>
</ul>
<hr data-start="3926" data-end="3929">
<h2 data-start="3931" data-end="3956">Example Configurations</h2>
<h3 data-start="3958" data-end="3973">Basic Setup</h3>
<pre class="overflow-visible! px-0!" data-start="3975" data-end="4023"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>appraisal_training:</span><br><span>- pouches</span><br><span>- gear</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="4025" data-end="4043">Low Rank Setup</h3>
<pre class="overflow-visible! px-0!" data-start="4045" data-end="4103"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>appraisal_training:</span><br><span>- zills</span><br><span>- pouches</span><br><span>- bundle</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="4105" data-end="4124">High Rank Setup</h3>
<pre class="overflow-visible! px-0!" data-start="4126" data-end="4180"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>appraisal_training:</span><br><span>- pouches</span><br><span>- gear</span><br><span>- art</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4182" data-end="4185">
<h2 data-start="4187" data-end="4206">Standalone Usage</h2>
<pre class="overflow-visible! px-0!" data-start="4208" data-end="4226"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;appraisal</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4228" data-end="4231">
<h2 data-start="4233" data-end="4257">With Training Manager</h2>
<pre class="overflow-visible! px-0!" data-start="4259" data-end="4301"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>crossing_training:</span><br><span>- Appraisal</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4303" data-end="4306">
<h2 data-start="4308" data-end="4335">Example T2 Configuration</h2>
<pre class="overflow-visible! px-0!" data-start="4337" data-end="4417"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>- skill: Athletics</span><br><span>  start: 10</span><br><span>  scripts:</span><br><span>  - go2 1234</span><br><span>  - appraisal</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<!--EndFragment-->
</body>
</html>