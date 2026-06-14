# HTML Report Template

When generating the resume report, use the following HTML structure. Adapt the content dynamically but keep the visual design consistent.

## Template

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>简历优化报告</title>
<style>
  :root {
    --primary: #2D5016;
    --primary-light: #4A7C28;
    --accent: #E8A838;
    --bg: #FAFAF7;
    --card: #FFFFFF;
    --text: #1A1A1A;
    --text-secondary: #666666;
    --border: #E5E5E0;
    --p0-bg: #FFF0F0;
    --p0-border: #E74C3C;
    --p0-text: #C0392B;
    --p1-bg: #FFF8E7;
    --p1-border: #F39C12;
    --p1-text: #D68910;
    --p2-bg: #F0F7FF;
    --p2-border: #3498DB;
    --p2-text: #2980B9;
    --good: #27AE60;
    --radius: 12px;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.7;
    padding: 24px;
    max-width: 900px;
    margin: 0 auto;
  }

  /* Header */
  .header {
    text-align: center;
    padding: 48px 24px;
    margin-bottom: 32px;
  }
  .header h1 {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 8px;
    color: var(--primary);
  }
  .header .subtitle {
    font-size: 14px;
    color: var(--text-secondary);
  }

  /* Score Section */
  .score-section {
    display: flex;
    gap: 32px;
    margin-bottom: 32px;
    align-items: flex-start;
  }
  .score-gauge {
    flex-shrink: 0;
    width: 180px;
    height: 180px;
    position: relative;
  }
  .score-gauge svg { width: 100%; height: 100%; }
  .score-gauge .score-text {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
  }
  .score-gauge .score-number {
    font-size: 48px;
    font-weight: 800;
    color: var(--primary);
    line-height: 1;
  }
  .score-gauge .score-label {
    font-size: 13px;
    color: var(--text-secondary);
    margin-top: 4px;
  }
  .score-dimensions { flex: 1; }
  .dimension {
    display: flex;
    align-items: center;
    margin-bottom: 12px;
    font-size: 14px;
  }
  .dimension .dim-name {
    width: 140px;
    flex-shrink: 0;
    color: var(--text-secondary);
  }
  .dimension .dim-bar {
    flex: 1;
    height: 8px;
    background: var(--border);
    border-radius: 4px;
    overflow: hidden;
    margin: 0 12px;
  }
  .dimension .dim-fill {
    height: 100%;
    border-radius: 4px;
    transition: width 0.6s ease;
  }
  .dimension .dim-score {
    width: 60px;
    text-align: right;
    font-weight: 600;
    font-size: 13px;
  }

  /* Cards */
  .card {
    background: var(--card);
    border-radius: var(--radius);
    border: 1px solid var(--border);
    padding: 28px;
    margin-bottom: 24px;
  }
  .card h2 {
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 20px;
    padding-bottom: 12px;
    border-bottom: 2px solid var(--border);
  }

  /* Issues */
  .issue-group { margin-bottom: 24px; }
  .issue-group:last-child { margin-bottom: 0; }
  .issue-group-header {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 4px 14px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 16px;
  }
  .p0-header { background: var(--p0-bg); color: var(--p0-text); border: 1px solid var(--p0-border); }
  .p1-header { background: var(--p1-bg); color: var(--p1-text); border: 1px solid var(--p1-border); }
  .p2-header { background: var(--p2-bg); color: var(--p2-text); border: 1px solid var(--p2-border); }

  .issue {
    padding: 16px;
    border-radius: 8px;
    margin-bottom: 12px;
    border-left: 4px solid;
  }
  .issue-p0 { background: var(--p0-bg); border-color: var(--p0-border); }
  .issue-p1 { background: var(--p1-bg); border-color: var(--p1-border); }
  .issue-p2 { background: var(--p2-bg); border-color: var(--p2-border); }
  .issue-title {
    font-weight: 600;
    font-size: 15px;
    margin-bottom: 8px;
  }
  .issue-desc {
    font-size: 14px;
    color: var(--text-secondary);
    margin-bottom: 12px;
  }

  /* Before/After */
  .comparison {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-top: 12px;
  }
  .comparison-box {
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    line-height: 1.8;
  }
  .before {
    background: #FEF2F2;
    border: 1px solid #FECACA;
    color: #991B1B;
  }
  .before::before {
    content: "原文 ✗";
    display: block;
    font-weight: 700;
    font-size: 11px;
    text-transform: uppercase;
    margin-bottom: 6px;
    opacity: 0.7;
  }
  .after {
    background: #F0FDF4;
    border: 1px solid #BBF7D0;
    color: #166534;
  }
  .after::before {
    content: "优化后 ✓";
    display: block;
    font-weight: 700;
    font-size: 11px;
    text-transform: uppercase;
    margin-bottom: 6px;
    opacity: 0.7;
  }

  /* Optimized Resume */
  .resume-content {
    font-size: 14px;
    line-height: 2;
  }
  .resume-content h3 {
    font-size: 16px;
    color: var(--primary);
    margin: 20px 0 10px;
    padding-bottom: 6px;
    border-bottom: 1px solid var(--border);
  }
  .resume-content ul {
    padding-left: 20px;
    margin: 8px 0;
  }
  .resume-content li { margin-bottom: 6px; }
  .resume-content strong { color: var(--primary-light); }

  /* Checklist */
  .checklist { list-style: none; padding: 0; }
  .checklist li {
    padding: 8px 0;
    font-size: 14px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .checklist li:last-child { border-bottom: none; }
  .check-pass { color: var(--good); }
  .check-fail { color: var(--p0-text); }

  /* JD Match: Verdict banner */
  .verdict {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 16px 20px;
    border-radius: var(--radius);
    font-size: 15px;
    font-weight: 600;
    margin-top: 16px;
  }
  .verdict-go { background: #F0FDF4; color: #166534; border: 1px solid #BBF7D0; }
  .verdict-maybe { background: var(--p1-bg); color: var(--p1-text); border: 1px solid var(--p1-border); }
  .verdict-risky { background: var(--p0-bg); color: var(--p0-text); border: 1px solid var(--p0-border); }

  /* JD Match: Risk cards (the centerpiece — visually loud) */
  .risk-section { border: 2px solid var(--p0-border); }
  .risk-card {
    padding: 16px 18px;
    border-radius: 8px;
    margin-bottom: 14px;
    border-left: 5px solid;
    background: var(--card);
  }
  .risk-fatal { border-color: var(--p0-border); background: var(--p0-bg); }
  .risk-high { border-color: var(--p1-border); background: var(--p1-bg); }
  .risk-mid { border-color: var(--p2-border); background: var(--p2-bg); }
  .risk-head {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 6px;
    flex-wrap: wrap;
  }
  .risk-title { font-weight: 700; font-size: 15px; }
  .severity-badge {
    font-size: 11px;
    font-weight: 700;
    padding: 2px 10px;
    border-radius: 12px;
  }
  .sev-fatal { background: var(--p0-border); color: #fff; }
  .sev-high { background: var(--p1-border); color: #fff; }
  .sev-mid { background: var(--p2-border); color: #fff; }
  .fix-tag {
    font-size: 11px;
    font-weight: 600;
    padding: 2px 10px;
    border-radius: 12px;
    border: 1px solid var(--border);
    color: var(--text-secondary);
  }
  .fix-rewrite { border-color: var(--good); color: var(--good); }
  .fix-gap { border-color: var(--p0-border); color: var(--p0-text); }
  .risk-desc { font-size: 14px; color: var(--text); }

  /* JD Match: Requirement matching table */
  .req-row {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    padding: 12px 0;
    border-bottom: 1px solid var(--border);
    font-size: 14px;
  }
  .req-row:last-child { border-bottom: none; }
  .req-state {
    flex-shrink: 0;
    width: 90px;
    font-weight: 700;
    font-size: 13px;
  }
  .state-match { color: var(--good); }
  .state-partial { color: var(--p1-text); }
  .state-gap { color: var(--p0-text); }
  .req-row.is-gap { background: var(--p0-bg); border-radius: 6px; padding: 12px; margin: 2px 0; border-bottom: none; }
  .req-row.is-partial { background: var(--p1-bg); border-radius: 6px; padding: 12px; margin: 2px 0; border-bottom: none; }
  .req-text { flex: 1; }
  .req-text .req-name { font-weight: 600; }
  .req-text .req-note { color: var(--text-secondary); font-size: 13px; display: block; margin-top: 2px; }

  /* Footer */
  .footer {
    text-align: center;
    padding: 24px;
    font-size: 12px;
    color: var(--text-secondary);
  }

  /* Responsive */
  @media (max-width: 640px) {
    body { padding: 16px; }
    .score-section { flex-direction: column; align-items: center; }
    .comparison { grid-template-columns: 1fr; }
    .dimension .dim-name { width: 100px; font-size: 12px; }
  }
</style>
</head>
<body>

<div class="header">
  <h1>简历优化报告</h1>
  <p class="subtitle">目标岗位：{{TARGET_POSITION}} · 生成时间：{{DATE}}</p>
</div>

<!-- Score Dashboard -->
<div class="card">
  <div class="score-section">
    <div class="score-gauge">
      <svg viewBox="0 0 120 120">
        <circle cx="60" cy="60" r="54" fill="none" stroke="#E5E5E0" stroke-width="8"/>
        <circle cx="60" cy="60" r="54" fill="none" stroke="{{SCORE_COLOR}}" stroke-width="8"
          stroke-dasharray="{{DASH_ARRAY}}" stroke-dashoffset="{{DASH_OFFSET}}"
          stroke-linecap="round" transform="rotate(-90 60 60)"/>
      </svg>
      <div class="score-text">
        <div class="score-number">{{TOTAL_SCORE}}</div>
        <div class="score-label">总分</div>
      </div>
    </div>
    <div class="score-dimensions">
      <!-- Repeat for each dimension -->
      <div class="dimension">
        <span class="dim-name">{{DIM_NAME}}</span>
        <div class="dim-bar"><div class="dim-fill" style="width:{{DIM_PCT}}%;background:{{DIM_COLOR}}"></div></div>
        <span class="dim-score">{{DIM_SCORE}}/{{DIM_MAX}}</span>
      </div>
    </div>
  </div>
</div>

<!-- Issues -->
<div class="card">
  <h2>优化建议</h2>

  <!-- P0 Group -->
  <div class="issue-group">
    <div class="issue-group-header p0-header">P0 必须修改 ({{P0_COUNT}})</div>
    <div class="issue issue-p0">
      <div class="issue-title">{{ISSUE_TITLE}}</div>
      <div class="issue-desc">{{ISSUE_DESC}}</div>
      <div class="comparison">
        <div class="comparison-box before">{{ORIGINAL_TEXT}}</div>
        <div class="comparison-box after">{{IMPROVED_TEXT}}</div>
      </div>
    </div>
  </div>

  <!-- P1 Group -->
  <div class="issue-group">
    <div class="issue-group-header p1-header">P1 建议修改 ({{P1_COUNT}})</div>
    <!-- issues... -->
  </div>

  <!-- P2 Group -->
  <div class="issue-group">
    <div class="issue-group-header p2-header">P2 锦上添花 ({{P2_COUNT}})</div>
    <!-- issues... -->
  </div>
</div>

<!-- Optimized Resume -->
<div class="card">
  <h2>优化后的简历</h2>
  <div class="resume-content">
    {{OPTIMIZED_RESUME_HTML}}
  </div>
</div>

<!-- Checklist -->
<div class="card">
  <h2>自检清单</h2>
  <ul class="checklist">
    <li><span class="{{CHECK_CLASS}}">{{CHECK_ICON}}</span> {{CHECK_TEXT}}</li>
    <!-- Repeat... -->
  </ul>
</div>

<div class="footer">
  由简历优化器生成 · Powered by Claude
</div>

</body>
</html>
```

## How to Use This Template

When generating the report:

1. **Calculate the SVG gauge**: `stroke-dasharray` = `2 * π * 54 ≈ 339.29`. The filled portion = `339.29 * (score / 100)`. Set `stroke-dashoffset` = `339.29 - filled`.

2. **Dimension bar colors**: Use the accent color for good scores (>70%), primary for medium (50-70%), and P0 red for low (<50%).

3. **Score color logic**:
   - 85+: `#27AE60` (green)
   - 70-84: `var(--primary)` (green-dark)
   - 55-69: `var(--accent)` (amber)
   - <55: `var(--p0-border)` (red)

4. **Issue rendering**: For each issue, show original text and improved version side by side. If there's no original text to compare (e.g., missing section), just show the suggestion.

5. **Checklist**: Mark items as pass (✓ green) or fail (✗ red) based on the analysis.

6. **Save and open**: Save the file as `resume-report.html` in the current directory and open it with `open resume-report.html`.

---

## JD Match Report Sections (Mode 4)

For **JD 匹配分析**, save the file as `jd-match-report.html`. Reuse the same `<style>` block (the JD-specific classes are already included) and the same header/gauge. The key difference is the **section order and emphasis**: the verdict + risk points come first and are the loudest elements; matched requirements stay understated. Use this body structure:

```html
<div class="header">
  <h1>JD 匹配分析报告</h1>
  <p class="subtitle">目标岗位：{{TARGET_POSITION}} · 生成时间：{{DATE}}</p>
</div>

<!-- 1. Match Dashboard + verdict -->
<div class="card">
  <div class="score-section">
    <div class="score-gauge">
      <svg viewBox="0 0 120 120">
        <circle cx="60" cy="60" r="54" fill="none" stroke="#E5E5E0" stroke-width="8"/>
        <circle cx="60" cy="60" r="54" fill="none" stroke="{{SCORE_COLOR}}" stroke-width="8"
          stroke-dasharray="{{DASH_ARRAY}}" stroke-dashoffset="{{DASH_OFFSET}}"
          stroke-linecap="round" transform="rotate(-90 60 60)"/>
      </svg>
      <div class="score-text">
        <div class="score-number">{{MATCH_PCT}}%</div>
        <div class="score-label">匹配度</div>
      </div>
    </div>
    <div class="score-dimensions">
      <!-- Optional: per-category match bars (硬性门槛 / 核心职责 / 加分项) -->
      <div class="dimension">
        <span class="dim-name">{{CATEGORY}}</span>
        <div class="dim-bar"><div class="dim-fill" style="width:{{CAT_PCT}}%;background:{{CAT_COLOR}}"></div></div>
        <span class="dim-score">{{CAT_LABEL}}</span>
      </div>
    </div>
  </div>
  <!-- verdict-go / verdict-maybe / verdict-risky depending on score -->
  <div class="verdict verdict-{{VERDICT_CLASS}}">{{VERDICT_ICON}} {{VERDICT_TEXT}}</div>
</div>

<!-- 2. 风险点 — THE CENTERPIECE, placed high and loud -->
<div class="card risk-section">
  <h2>⚠️ 风险点（最可能被刷的地方）</h2>
  <!-- one .risk-card per risk; order fatal → high → mid -->
  <div class="risk-card risk-fatal">
    <div class="risk-head">
      <span class="risk-title">{{RISK_TITLE}}</span>
      <span class="severity-badge sev-fatal">致命</span>
      <span class="fix-tag fix-gap">无法改写 · 真实差距</span>
    </div>
    <div class="risk-desc">{{RISK_DESC}}</div>
  </div>
  <div class="risk-card risk-high">
    <div class="risk-head">
      <span class="risk-title">{{RISK_TITLE}}</span>
      <span class="severity-badge sev-high">较高</span>
      <span class="fix-tag fix-rewrite">可通过改写缓解</span>
    </div>
    <div class="risk-desc">{{RISK_DESC}}</div>
  </div>
</div>

<!-- 3. 逐条匹配 — gaps/partials emphasized, matches understated -->
<div class="card">
  <h2>逐条匹配（JD 要求 vs 简历）</h2>
  <!-- list gaps and partials FIRST, then matches -->
  <div class="req-row is-gap">
    <span class="req-state state-gap">❌ 不匹配</span>
    <div class="req-text"><span class="req-name">{{REQUIREMENT}}</span><span class="req-note">{{NOTE}}</span></div>
  </div>
  <div class="req-row is-partial">
    <span class="req-state state-partial">⚠️ 部分匹配</span>
    <div class="req-text"><span class="req-name">{{REQUIREMENT}}</span><span class="req-note">{{NOTE}}</span></div>
  </div>
  <div class="req-row">
    <span class="req-state state-match">✅ 匹配</span>
    <div class="req-text"><span class="req-name">{{REQUIREMENT}}</span><span class="req-note">{{NOTE}}</span></div>
  </div>
</div>

<!-- 4. 优化后的简历 — JD-tailored, with before/after on the bullets you re-aimed -->
<div class="card">
  <h2>优化后的简历（针对本岗位定向优化）</h2>
  <div class="resume-content">{{OPTIMIZED_RESUME_HTML}}</div>
</div>

<!-- 5. Checklist — JD-specific action items before applying -->
<div class="card">
  <h2>投递前自检清单</h2>
  <ul class="checklist">
    <li><span class="{{CHECK_CLASS}}">{{CHECK_ICON}}</span> {{CHECK_TEXT}}</li>
  </ul>
</div>
```

JD-match rendering notes:

1. **Gauge `MATCH_PCT`** uses the same SVG math as the score gauge (filled = `339.29 * pct/100`). Color by match band: 80+ green, 60-79 `var(--accent)`, 40-59 amber/`--p1`, <40 red.

2. **Verdict** — pick the class and copy by score band:
   - 80+ → `verdict-go`, e.g. "✅ 高度匹配，建议投递。把匹配点写得更突出即可。"
   - 60-79 → `verdict-maybe`, e.g. "🟡 有机会，但有明显短板，按下方优化后再投通过率更高。"
   - 40-59 → `verdict-risky`, e.g. "🟠 偏弱，存在硬伤，谨慎投递（见风险点）。"
   - <40 → `verdict-risky`, e.g. "🔴 匹配度低，大概率被刷，方向性差距见下方。"

3. **Risk cards drive everything.** Map severity → `risk-fatal`/`risk-high`/`risk-mid` and `sev-*` badge. Map fixability → `fix-rewrite`（可改写缓解）or `fix-gap`（真实差距，无法改写）. Be honest: if a hard gate is missed, it's `致命` + `真实差距`.

4. **逐条匹配 ordering:** render ❌ gaps first, ⚠️ partials second, ✅ matches last — so the eye lands on what's wrong. Never fabricate a match to inflate the score.

5. **Optimized resume must be JD-tailored**, not a generic cleanup — re-aimed, keyword-aligned (truthfully), reordered to lead with JD-relevant evidence.

6. **Save and open**: save as `jd-match-report.html` and open with `open jd-match-report.html`.
