<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">BeaneCounter v1.0 - Feature List</h1>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📊 Core Stats Tracking</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">CSV Import &amp; Management</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Automatic CSV type detection</strong> - Distinguishes pitching vs batting files automatically</li>
<li class="whitespace-normal break-words pl-2"><strong>Player stat aggregation</strong> - Same-name players across multiple uploads are combined intelligently</li>
<li class="whitespace-normal break-words pl-2"><strong>Weighted stat calculations</strong> - Rate stats (ERA, AVG, OBP, etc.) use IP-weighted or PA-weighted averages</li>
<li class="whitespace-normal break-words pl-2"><strong>Cumulative stats</strong> - Counting stats (G, H, HR, WAR, etc.) are summed properly</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Data Validation &amp; Security</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Exact header matching</strong> - Requires specific column headers to prevent wrong file uploads</li>
<li class="whitespace-normal break-words pl-2"><strong>File size limit</strong> - Max 1MB to prevent oversized uploads</li>
<li class="whitespace-normal break-words pl-2"><strong>Duplicate detection</strong> - SHA-256 content hashing prevents the same CSV from being uploaded twice to a tournament</li>
<li class="whitespace-normal break-words pl-2"><strong>Sanity checks</strong> - Validates headers exist, data rows exist, and Name column has values</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Pitching Stats (25 columns)</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>POS, Name, T, OVR, VAR, G, GS, IP, BF, ERA, AVG, OBP, BABIP, WHIP, 
</span></span><span>BRA/9, HR/9, H/9, BB/9, K/9, LOB%, ERA+, FIP, FIP-, WAR, SIERA</span></code></pre></div></div>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>IP/G calculated</strong> - Auto-calculated innings per game appearance</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Batting Stats (28 columns)</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>POS, Name, B, OVR, VAR, G, GS, PA, AB, H, 2B, 3B, HR, BB%, SO, GIDP, 
</span></span><span>AVG, OBP, SLG, wOBA, OPS, OPS+, BABIP, wRC+, wRAA, WAR, SB%, BsR</span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🎨 Visual Features</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Conditional Stat Coloring</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
Stat | Green | Red | Default
-- | -- | -- | --
WAR | ≥ 0 | < 0 | -
wOBA | > .320 | < .320 | = .320
SIERA | < 3.90 | > 3.90 | = 3.90

</div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Security Features</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>SHA-256 hashed passwords</strong> - Passwords stored as hashes, not plaintext</li>
<li class="whitespace-normal break-words pl-2"><strong>Session-based auth</strong> - Stays logged in until browser tab closes</li>
<li class="whitespace-normal break-words pl-2"><strong>Server-side storage</strong> - Hashes stored in Supabase, not in client code</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📄 Info &amp; FAQ Page</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Markdown Editor</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Headings</strong> - # H1, ## H2, ### H3</li>
<li class="whitespace-normal break-words pl-2"><strong>Bold/Italic</strong> - **bold**, *italic*</li>
<li class="whitespace-normal break-words pl-2"><strong>Links</strong> - [text](url)</li>
<li class="whitespace-normal break-words pl-2"><strong>Images</strong> - ![alt](image-url)</li>
<li class="whitespace-normal break-words pl-2"><strong>Lists</strong> - - item</li>
<li class="whitespace-normal break-words pl-2"><strong>Inline code</strong> - `code`</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Features</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Live preview</strong> while editing</li>
<li class="whitespace-normal break-words pl-2"><strong>Multiple sections</strong> - Add, remove, reorder sections</li>
<li class="whitespace-normal break-words pl-2"><strong>Master password protected</strong> editing</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📺 Videos Page</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Supported Platforms</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>YouTube</strong> - Full URL or youtu.be links</li>
<li class="whitespace-normal break-words pl-2"><strong>Twitch</strong> - Clips and VODs</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Features</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Thumbnail previews</strong> - Auto-fetched for YouTube</li>
<li class="whitespace-normal break-words pl-2"><strong>In-page player</strong> - Watch without leaving the site</li>
<li class="whitespace-normal break-words pl-2"><strong>Custom titles</strong> - Add descriptive titles</li>
<li class="whitespace-normal break-words pl-2"><strong>Master password protected</strong> - Add/remove videos</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🌐 Technical</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Stack</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Frontend</strong> - React + React Router</li>
<li class="whitespace-normal break-words pl-2"><strong>Backend</strong> - Supabase (PostgreSQL)</li>
<li class="whitespace-normal break-words pl-2"><strong>Hosting</strong> - Vercel with GitHub auto-deploy</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Database Tables</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">tournaments</code> - Stats data, categories, upload hashes</li>
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">site_content</code> - Auth hashes, Info page content, Videos</li></ul><!--EndFragment-->
</body>
</html>