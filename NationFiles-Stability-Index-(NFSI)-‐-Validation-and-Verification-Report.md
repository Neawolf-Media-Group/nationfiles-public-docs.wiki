<h1>NationFiles Stability Index (NFSI) - Validation and Verification Report</h1>

<p>
    <strong>Abstract:</strong> This report describes the methodology, data provenance, and technical traceability of the NationFiles Stability Index (NFSI) and the 7-day forecast. It is intended for universities, public authorities, and accredited auditors to verify and endorse the credibility and reproducibility of the system. NationFiles is committed to absolute transparency: all formulas and parameters stated correspond to the actual implementation; no values are invented or adjusted ex post. The NFSI is suitable as a reliable reference for scientific studies and audits.
</p>

<hr />

<h2>Summary</h2>
<p>
    The NFSI is based on a three-layer aggregation (Layer 1: indicators, Layer 2: thematic smoothing with 7-day inertia, Layer 3: weighted final score including crash mode). All weights and formulas are fixed and implemented accordingly.
</p>
<p>
    Data are drawn from public and licensed sources (e.g. World Bank, ACLED, INTERPOL, GDELT); full provenance and licenses are available in the data inventory and at 
    <a href="https://nationfiles.com/en/legal/sources/" target="_blank">/legal/sources/</a>.
</p>
<p>
    The 7-day forecast uses a VAR-based method with 90-day history and multiple time series (e.g. world index, country-specific news risk). The methodology is consistently documented here and in the implementation.
</p>
<p>
    Governance includes version control, audit trail, and defined processes for external auditors.
</p>

<hr />

<h2>Scope and target audience</h2>
<ul>
    <li><strong>Target audience:</strong> universities, research institutions, national and international authorities, and accredited auditors.</li>
    <li><strong>Geographic coverage:</strong> global.</li>
    <li><strong>Temporal coverage:</strong> from February 2026 onwards, ongoing.</li>
    <li><strong>Disclaimer:</strong> Not in scope: individual investment or financial advice; the NFSI serves to assess stability and risk.</li>
</ul>

<hr />

<h2>Integrity and credibility of the NFSI</h2>
<p>
    NationFiles and the NFSI are designed to serve as a trusted reference in scientific studies, audits, and regulatory assessments.
</p>
<ul>
    <li><strong>No invented values:</strong> All NFSI values and forecasts are produced solely from documented formulas. No manual overrides.</li>
    <li><strong>Fully code-based and documented:</strong> Every calculation step (Layers 1–4) is implemented in code and described with constants and formulas.</li>
    <li><strong>Provenance and audit trail:</strong> Data origin and update frequencies are documented; changes are versioned.</li>
    <li><strong>Algorithmic interpretations:</strong> These do not represent official assessments. Infrastructure details are in the Global Security &amp; Resilience Statement.</li>
    <li><strong>Error correction:</strong> Reporting to data@nationfiles.com leads to source review and automatic recalculation.</li>
</ul>

<hr />

<h2>Absolute transparency</h2>
<p>
    NationFiles is committed to full transparency. There are no hidden parameters or opaque corrections.
</p>
<ul>
    <li><strong>Disclosed:</strong> All formulas, calculation steps, and a complete constants table.</li>
    <li><strong>Data inventory:</strong> Origin, license, and thematic weight of all sources.</li>
    <li><strong>No secret weightings:</strong> The weight matrix is documented; technical artefacts are accessible to authorized auditors.</li>
    <li><strong>Reconstruction:</strong> Every published NFSI value can be reconstructed from the documented formulas and input data.</li>
</ul>

<hr />

<h2>How to cite this report</h2>
<p>
    Neawolf Media Group / NationFiles (2026). Validation and Verification Report — NationFiles Stability Index (NFSI). Version 1.0. Aachen. Document ID: VVR-2026-03-07.
</p>
<p>
    <em>Short: NationFiles (2026). NFSI Validation Report. VVR-2026-03-07.</em>
</p>

<hr />

<h2>System architecture and data pipeline</h2>
<p>
    Data flow: Ingestion &rarr; Preprocessing &rarr; Layer 1 (indicators) &rarr; Layer 2 (thematic aggregation) &rarr; Layer 3 (final score) &rarr; Delivery via API.
</p>

<hr />

<h2>Weighting, scales, and normalization</h2>

<h3>Value ranges (scales) at a glance</h3>
<table border="1" cellpadding="5" cellspacing="0">
    <thead>
        <tr>
            <th>Quantity</th>
            <th>Range</th>
            <th>Meaning</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Raw value (raw)</td>
            <td>source-specific</td>
            <td>Original value from the data source (e.g. count, percentage).</td>
        </tr>
        <tr>
            <td>score_row</td>
            <td>[0, 100]</td>
            <td>After Layer 1: one score per row. Default 50 if spread is zero.</td>
        </tr>
        <tr>
            <td>dayScore</td>
            <td>[0, 100]</td>
            <td>After Layer 2: daily score per connector/country.</td>
        </tr>
        <tr>
            <td>score_final</td>
            <td>[0, 100]</td>
            <td>Layer 2 output: 0.6×dayScore + 0.4×previous day.</td>
        </tr>
        <tr>
            <td>baseScore</td>
            <td>[0, 100]</td>
            <td>Weighted average of all connector scores (Layer 3).</td>
        </tr>
        <tr>
            <td>rawScore / nfsi_raw</td>
            <td>[1, 100]</td>
            <td>After malus/bonus adjustments.</td>
        </tr>
        <tr>
            <td>NFSI_Today</td>
            <td>[1, 100]</td>
            <td>Final index after Layer 4 (inertia).</td>
        </tr>
    </tbody>
</table>

<h3>Layer 1 — Normalization and direction</h3>
<p>
    Formula: <code>normalized = (raw − min_raw) / span × 100</code>.
    Interpretion: "higher raw = worse stability" &rarr; <code>score_row = 100 − normalized</code>; else <code>score_row = normalized</code>.
</p>

<h3>Layer 2 — Today vs. previous day weight</h3>
<ul>
    <li><strong>Security group:</strong> daily score is the MIN of row scores.</li>
    <li><strong>Other groups:</strong> arithmetic mean of array with dummies 0, 100 and pad 50.</li>
    <li><strong>Smoothing:</strong> <code>score_final = 0.6 × dayScore + 0.4 × yesterday</code>.</li>
</ul>

<h3>Layer 3 — Connector weights and adjustments</h3>
<p>
    Effective weight: <code>effW_n = group_n × (scoreValue_n/100) × updateMult_n</code>.
    Adjustments: Conflict malus, fragility malus, small-country malus, population bonus, and WGI pull.
</p>

<h3>Layer 4 — Inertia and daily change cap</h3>
<p>
    Standard inertia: 80% previous day, 20% today. Daily change capped at &plusmn;3 points.
    In security crisis (min security &lt; 25), smoothing is bypassed for real-time reflection.
</p>

<hr />

<h2>Data inventory — NFSI Sources (Selection)</h2>
<table border="1" cellpadding="5" cellspacing="0">
    <thead>
        <tr>
            <th>Source</th>
            <th>Update</th>
            <th>Coverage</th>
            <th>Weight</th>
        </tr>
    </thead>
    <tbody>
        <tr><td>Acled (Conflict)</td><td>wöchentlich</td><td>Global</td><td>95</td></tr>
        <tr><td>UcdpGed (Conflict)</td><td>täglich</td><td>Global</td><td>85</td></tr>
        <tr><td>Gdelt (Radar)</td><td>mehrmals täglich</td><td>Global</td><td>85</td></tr>
        <tr><td>World Bank (WGI)</td><td>wöchentlich</td><td>Global</td><td>85</td></tr>
        <tr><td>News Risk (Proprietary)</td><td>täglich</td><td>Global</td><td>100</td></tr>
        <tr><td>Travel Advisories</td><td>täglich</td><td>Global</td><td>75-80</td></tr>
    </tbody>
</table>

<hr />

<h2>Calculation Reference &amp; Formulas</h2>
<p><strong>Simplified Live Signal Logic:</strong></p>
<pre>
LIVE_BASE = 50
FOR each source: LIVE_BASE += (Goldstein_avg × k1) + (Tone_avg × k2) + (Sentiment_avg × k2)
IF risk_avg > threshold THEN LIVE_BASE −= (risk_avg − threshold) × k3
LIVE_BASE = CLAMP(LIVE_BASE, 0, 100)
</pre>

<p><strong>Layer 3 Final Score (Raw):</strong></p>
<pre>
baseScore = SUM(score_node × effective_weight) / SUM(effective_weight)
IF minSec < 70 THEN baseScore -= MIN(35, (70 - minSec) * 1.0)
finalScore = rawScore + (100 - rawScore) * (est_total/100) * 0.95
</pre>

<hr />

<h2>Glossary</h2>
<ul>
    <li><strong>NFSI:</strong> NationFiles Stability Index (0-100).</li>
    <li><strong>Goldstein scale:</strong> GDELT metric (-10 to +10) translated to stability scores.</li>
    <li><strong>Inertia:</strong> Temporal smoothing to dampen short-term noise.</li>
    <li><strong>Crash mode:</strong> Real-time bypass of smoothing during acute crises.</li>
</ul>

<hr />

<h2>Author &amp; Institutional Metadata</h2>
<p>
    <strong>Author:</strong> Sven Schmidt (Sven Neawolf)<br />
    <strong>Lead Architect:</strong> <a href="https://www.wikidata.org/wiki/Q139553602" target="_blank">Naciro AI Engine</a><br />
    <strong>Researcher ID:</strong> <a href="https://orcid.org/0009-0002-5010-1902" target="_blank">ORCID 0009-0002-5010-1902</a><br />
    <strong>Semantic ID:</strong> <a href="https://www.wikidata.org/wiki/Q139553554" target="_blank">Wikidata Q139553554</a><br />
    <strong>Organization:</strong> <a href="https://www.wikidata.org/wiki/Q139474781" target="_blank">Neawolf Media Group (Q139474781)</a><br />
    <strong>Official Source:</strong> <a href="https://nationfiles.com" target="_blank">nationfiles.com</a>
</p>

<p>
    <strong>Reference:</strong> Schmidt, Sven (2026). <em>NationFiles Stability Index (NFSI) - Validation and Verification Report</em>. Neawolf Media Group. DOI: <a href="https://doi.org/10.5281/zenodo.19758942" target="_blank">10.5281/zenodo.19758942</a>
</p>