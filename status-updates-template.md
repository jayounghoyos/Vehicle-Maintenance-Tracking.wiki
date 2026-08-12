# The techer's template was quite ugly (80's style) so i asked claude design to do a better template

```bash
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Status Report — MTS (RFP-012)</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#16233B;
    --paper:#FAFBFD;
    --line:#E3E8F0;
    --muted:#67748C;
    --green:#2E9E6B; --green-bg:#E7F5EE;
    --blue:#3E7BD6;  --blue-bg:#EAF1FB;
    --red:#C6413E;   --red-bg:#FBEBEA;
    --amber:#B97F14; --amber-bg:#FBF3DF;
  }
  *{box-sizing:border-box;margin:0}
  body{
    font-family:'Inter',-apple-system,BlinkMacSystemFont,'Segoe UI',Arial,sans-serif;
    background:#EDF0F5;
    color:var(--ink);
    display:flex;justify-content:center;
    padding:32px 16px;
  }
  .sheet{
    width:100%;max-width:960px;
    background:var(--paper);
    border:1px solid var(--line);
    border-radius:14px;
    overflow:hidden;
    box-shadow:0 8px 30px rgba(22,35,59,.08);
  }
  header{
    background:var(--ink);
    color:#fff;
    padding:28px 36px;
    display:flex;justify-content:space-between;align-items:flex-end;gap:16px;flex-wrap:wrap;
  }
  .brand{font-family:'Space Grotesk','Segoe UI',Arial,sans-serif;font-weight:700;font-size:13px;letter-spacing:.18em;text-transform:uppercase;opacity:.75}
  h1{font-family:'Space Grotesk','Segoe UI',Arial,sans-serif;font-weight:700;font-size:30px;margin-top:6px}
  .sub{font-size:13px;opacity:.7;margin-top:6px}
  .meta{text-align:right;font-size:13px;line-height:1.7;opacity:.85}
  .meta strong{font-weight:600;opacity:1}

  section{padding:24px 36px;border-bottom:1px solid var(--line)}
  .label{
    font-family:'Space Grotesk','Segoe UI',Arial,sans-serif;font-weight:700;
    font-size:12px;letter-spacing:.16em;text-transform:uppercase;
    color:var(--muted);margin-bottom:14px;
  }
  .objectives ul{list-style:none;display:grid;gap:10px}
  .objectives li{display:flex;gap:12px;font-size:15px;line-height:1.5}
  .objectives li::before{content:"";flex:0 0 6px;height:6px;border-radius:50%;background:var(--ink);margin-top:8px}

  .cols{display:grid;grid-template-columns:1fr 1.2fr;border-bottom:1px solid var(--line)}
  .cols section{border-bottom:none}
  .cols section:first-child{border-right:1px solid var(--line)}
  .notes p{font-size:14px;line-height:1.65;color:#3B475E;margin-bottom:10px;padding-left:14px;border-left:3px solid var(--line)}
  .notes p.alert{border-left-color:var(--red)}

  .task{
    display:flex;justify-content:space-between;align-items:center;gap:12px;
    padding:11px 0;border-bottom:1px dashed var(--line);font-size:14.5px;
  }
  .task:last-child{border-bottom:none}
  .task small{display:block;color:var(--muted);font-size:12.5px;margin-top:2px}
  .chip{
    display:inline-flex;align-items:center;gap:7px;
    font-size:12px;font-weight:600;letter-spacing:.02em;
    padding:4px 12px;border-radius:99px;white-space:nowrap;
  }
  .chip::before{content:"";width:7px;height:7px;border-radius:50%}
  .done{background:var(--green-bg);color:var(--green)} .done::before{background:var(--green)}
  .prog{background:var(--blue-bg);color:var(--blue)} .prog::before{background:var(--blue)}
  .block{background:var(--red-bg);color:var(--red)} .block::before{background:var(--red)}
  .delay{background:var(--amber-bg);color:var(--amber)} .delay::before{background:var(--amber)}

  .next{padding:20px 36px;font-size:14px;color:#3B475E}
  .next strong{color:var(--ink)}

  @media (max-width:720px){
    .cols{grid-template-columns:1fr}
    .cols section:first-child{border-right:none;border-bottom:1px solid var(--line)}
    header{padding:22px 24px} section,.next{padding-left:24px;padding-right:24px}
  }
  @media print{
    @page{size:A4 portrait;margin:9mm}
    /* without this Chrome prints the dark header and the chips as white */
    *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
    html,body{background:#fff;padding:0;margin:0;display:block}
    .sheet{box-shadow:none;border:none;border-radius:0;max-width:100%;width:100%}

    /* the header has to stay in two columns instead of stacking */
    header{padding:16px 22px;flex-wrap:nowrap;align-items:flex-start}
    h1{font-size:20px;margin-top:3px}
    .brand{font-size:10px;letter-spacing:.14em}
    .sub{font-size:11px;margin-top:3px}
    .meta{font-size:11px;line-height:1.5;white-space:nowrap}

    section{padding:13px 22px}
    .label{font-size:10px;margin-bottom:8px}
    .objectives ul{gap:5px}
    .objectives li{font-size:11.5px;line-height:1.4;gap:9px}
    .objectives li::before{flex-basis:5px;height:5px;margin-top:6px}

    .notes p{font-size:11px;line-height:1.45;margin-bottom:7px;padding-left:10px}
    .task{padding:6px 0;font-size:11.5px;gap:10px}
    .task small{font-size:10px;margin-top:1px}
    .chip{font-size:9.5px;padding:3px 9px;gap:5px}
    .chip::before{width:5px;height:5px}
    .next{padding:12px 22px;font-size:11.5px}

    /* nothing splits across pages */
    .task,.objectives li,.notes p{break-inside:avoid;page-break-inside:avoid}
  }
</style>
</head>
<body>
<div class="sheet">

  <header>
    <div>
      <div class="brand">Status report</div>
      <h1>Vehicle Maintenance Tracking System</h1>
      <div class="sub">RFP-012 · Client: City Logistics Fleet</div>
    </div>
    <div class="meta">
      <strong>August 11, 2026</strong><br><br>
      Juan Young · Software Development Team
    </div>
  </header>

  <section class="objectives">
    <div class="label">Objectives</div>
    <ul>
      <li>Deliver an internal application that brings together the vehicles, their maintenance schedules and the service history.</li>
      <li>Automatically work out which maintenance is overdue or coming up, by comparing the schedule</li>
      <li>Close the design phase with the documentation complete before implementation starts.</li>
    </ul>
  </section>

  <div class="cols">
    <section class="notes">
      <div class="label">Notes</div>
      <p>This first report consolidates everything done since the project started. From here on the reports will be weekly.</p>
      <p>The main diagrams are ready, but they still need refining and a few subdiagrams, especially the architecture one.</p>
      <p>Implementation has not started. The repository contains documentation only.</p>
    </section>

    <section>
      <div class="label">Tasks</div>
      <div class="task">
        <div>RFP-012 analysis and Statement of Work<small>Scope, objectives, roles and timeline defined</small></div>
        <span class="chip done">Completed</span>
      </div>
      <div class="task">
        <div>Project proposal<small>Formal response document for the client</small></div>
        <span class="chip done">Completed</span>
      </div>
      <div class="task">
        <div>Use case diagram<small>Three roles, with no overlap between them</small></div>
        <span class="chip done">Completed</span>
      </div>
      <div class="task">
        <div>Component diagram<small>Client, API and domain services over a single database</small></div>
        <span class="chip prog">In progress</span>
      </div>
      <div class="task">
        <div>Architecture diagram<small>React, NestJS and PostgreSQL in Docker on AWS; subdiagrams pending</small></div>
        <span class="chip prog">In progress</span>
      </div>
      <div class="task">
        <div>Data model (entity-relationship)<small>Four tables, published on dbdiagram</small></div>
        <span class="chip done">Completed</span>
      </div>
      <div class="task">
        <div>Mockups and brand manual<small>Four screens plus the visual identity</small></div>
        <span class="chip done">Completed</span>
      </div>
      <div class="task">
        <div>Project wiki on GitHub<small>Name and description published</small></div>
        <span class="chip prog">In progress</span>
      </div>
      <div class="task">
        <div>Vehicle profiles<small>First implementation milestone, due 19 September</small></div>
        <span class="chip prog">In progress</span>
      </div>
    </section>
  </div>

  <div class="next">
    <strong>Next report:</strong> Thursday, August 13, 2026
  </div>

</div>
</body>
</html>

```