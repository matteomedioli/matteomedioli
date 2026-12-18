<div align="center">
  <h1>Matteo Medioli</h1>
  <p><strong>Machine Learning Engineer · Applied AI, LLMs &amp; Knowledge Graphs @ Neo4j</strong></p>

  <p>
    <a href="https://www.linkedin.com/in/matteo-medioli-72806a110/">
      <img src="https://img.shields.io/badge/LinkedIn-Matteo_Medioli-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://neo4j.com">
      <img src="https://img.shields.io/badge/Neo4j-LLMs_%C3%97_Graphs-018BFF?style=for-the-badge&logo=neo4j&logoColor=white&labelColor=0B1324" alt="Neo4j" />
    </a>
    <a href="https://github.com/matteomedioli?tab=followers">
      <img src="https://img.shields.io/github/followers/matteomedioli?label=Followers&style=for-the-badge&logo=github&color=018BFF&labelColor=0B1324" alt="Followers" />
    </a>
  </p>
</div>

<p align="center">
  Building production AI at the intersection of <strong>Large Language Models</strong> and <strong>Graph Technology</strong> at <a href="https://neo4j.com">Neo4j</a>.<br/>
  Focused on GraphRAG, agentic workflows, high-throughput LLM inference, and scalable MLOps pipelines.<br/>
  <sub>Off-screen: snowboarding 🏂 · climbing 🧗 · playing drums 🥁</sub>
</p>

---

### `MATCH (m:Engineer)-[:CONTRIBUTES_TO]->(g:GitHub) RETURN m, g`

<p align="center">
  <img src="https://raw.githubusercontent.com/matteomedioli/matteomedioli/output/neo4j-contrib.svg" width="100%" alt="Matteo's Neo4j Contribution Property Graph" />
</p>

---

### Tech Stack

<table>
  <tr>
    <td width="165"><strong>LLMs &amp; Graph AI</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Neo4j-018BFF?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j" />
      <img src="https://img.shields.io/badge/Cypher-0B1324?style=for-the-badge&logo=neo4j&logoColor=018BFF" alt="Cypher" />
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
      <img src="https://img.shields.io/badge/Pydantic_AI-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
      <img src="https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude" />
      <img src="https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
      <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
      <img src="https://img.shields.io/badge/%F0%9F%A6%9E_OpenClaw-FF4500?style=for-the-badge&labelColor=0B1324" alt="OpenClaw" />
    </td>
  </tr>
  <tr>
    <td><strong>ML &amp; Inference</strong></td>
    <td>
      <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=dark" height="36" alt="PyTorch, TensorFlow, scikit-learn, OpenCV" /><br/>
      <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Hugging Face" />
      <img src="https://img.shields.io/badge/vLLM-30A3EA?style=flat-square&logoColor=white" alt="vLLM" />
      <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT" />
      <img src="https://img.shields.io/badge/Vertex_AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Vertex AI" />
    </td>
  </tr>
  <tr>
    <td><strong>Languages</strong></td>
    <td>
      <img src="https://skillicons.dev/icons?i=py,cpp,cs,rust,go,ts,java,bash&theme=dark" height="36" alt="Python, C++, C#, Rust, Go, TypeScript, Java, Bash" />
    </td>
  </tr>
  <tr>
    <td><strong>Cloud, MLOps &amp; APIs</strong></td>
    <td>
      <img src="https://skillicons.dev/icons?i=docker,kubernetes,gcp,aws,azure,postgres,fastapi,dotnet,react,linux,git&theme=dark" height="36" alt="Docker, Kubernetes, GCP, AWS, Azure, PostgreSQL, FastAPI, .NET, React, Linux, Git" /><br/>
      <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo" />
    </td>
  </tr>
</table>


<!-- NEO4J_SCRIPT_START
const USERNAME = process.env.GITHUB_USERNAME || "matteomedioli";
const TOKEN = process.env.GITHUB_TOKEN;
if (!TOKEN) {
  console.error("Missing GITHUB_TOKEN");
  process.exit(1);
}

const escapeXml = (s) =>
  String(s)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;");

const query = `
query($login: String!) {
  user(login: $login) {
    followers { totalCount }
    repositories(first: 100, ownerAffiliations: OWNER, isFork: false, privacy: PUBLIC) {
      totalCount
      nodes { stargazerCount primaryLanguage { name color } }
    }
    contributionsCollection {
      totalCommitContributions
      totalPullRequestContributions
      totalPullRequestReviewContributions
      restrictedContributionsCount
      contributionCalendar {
        totalContributions
        weeks { contributionDays { contributionCount date } }
      }
    }
  }
}`;

const res = await fetch("https://api.github.com/graphql", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ query, variables: { login: USERNAME } }),
});

const json = await res.json();
if (json.errors) {
  console.error(JSON.stringify(json.errors, null, 2));
  process.exit(1);
}

const user = json.data.user;
const cal = user.contributionsCollection.contributionCalendar;
const weeks = cal.weeks.slice(-52);

const totalContribs = cal.totalContributions;
const totalCommits =
  user.contributionsCollection.totalCommitContributions +
  user.contributionsCollection.restrictedContributionsCount;
const totalPRs = user.contributionsCollection.totalPullRequestContributions;
const totalReviews =
  user.contributionsCollection.totalPullRequestReviewContributions;
const totalStars = user.repositories.nodes.reduce(
  (a, r) => a + r.stargazerCount,
  0
);

let longestStreak = 0;
let running = 0;
for (const d of cal.weeks.flatMap((w) => w.contributionDays)) {
  if (d.contributionCount > 0) {
    running++;
    if (running > longestStreak) longestStreak = running;
  } else {
    running = 0;
  }
}

const langCounts = {};
for (const repo of user.repositories.nodes) {
  if (repo.primaryLanguage) {
    const { name, color } = repo.primaryLanguage;
    langCounts[name] = langCounts[name] || { count: 0, color: color || "#018BFF" };
    langCounts[name].count++;
  }
}
const topLangs = Object.entries(langCounts)
  .sort((a, b) => b[1].count - a[1].count)
  .slice(0, 4);

const clusterSize = Math.ceil(weeks.length / 12);
const monthNames = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
const monthNodes = [];
for (let i = 0; i < 12; i++) {
  const slice = weeks.slice(i * clusterSize, (i + 1) * clusterSize);
  if (!slice.length) continue;
  const count = slice
    .flatMap((w) => w.contributionDays)
    .reduce((a, d) => a + d.contributionCount, 0);
  const label = monthNames[new Date(slice[0].contributionDays[0].date).getUTCMonth()];
  monthNodes.push({ label, count });
}

const maxMonth = Math.max(...monthNodes.map((m) => m.count), 1);
const cx = 290;
const cy = 195;
const positionedMonths = monthNodes.map((m, idx) => {
  const angle = (idx / monthNodes.length) * Math.PI * 2 - Math.PI / 2;
  const radius = idx % 2 === 0 ? 112 : 142;
  return {
    ...m,
    x: +(cx + Math.cos(angle) * radius).toFixed(1),
    y: +(cy + Math.sin(angle) * (radius * 0.76)).toFixed(1),
    r: +(11 + (m.count / maxMonth) * 13).toFixed(1),
  };
});

const langPositions = [
  { x: 525, y: 88 },
  { x: 548, y: 162 },
  { x: 540, y: 242 },
  { x: 505, y: 310 },
];

function nodeColor(c) {
  if (c === 0) return { fill: "#161F33", opacity: "0.7", r: 4.2 };
  if (c <= 2) return { fill: "#0369A1", opacity: "0.9", r: 4.8 };
  if (c <= 5) return { fill: "#018BFF", opacity: "0.95", r: 5.3 };
  if (c <= 9) return { fill: "#00D2FF", opacity: "1", r: 5.8 };
  return { fill: "#38BDF8", opacity: "1", r: 6.3, glow: true };
}

let matrixCells = "";
let matrixEdges = "";
const gx = 44;
const gy = 392;
const gap = 15.6;
weeks.forEach((w, wi) => {
  w.contributionDays.forEach((d, di) => {
    const x = +(gx + wi * gap).toFixed(1);
    const y = +(gy + di * 14).toFixed(1);
    const st = nodeColor(d.contributionCount);
    if (
      di > 0 &&
      d.contributionCount > 0 &&
      w.contributionDays[di - 1].contributionCount > 0
    ) {
      const prevY = +(gy + (di - 1) * 14).toFixed(1);
      matrixEdges += `<line x1="${x}" y1="${prevY}" x2="${x}" y2="${y}" stroke="#018BFF" stroke-width="1.1" stroke-opacity="0.45"/>`;
    }
    if (
      wi > 0 &&
      d.contributionCount > 2 &&
      weeks[wi - 1].contributionDays[di] &&
      weeks[wi - 1].contributionDays[di].contributionCount > 2
    ) {
      const prevX = +(gx + (wi - 1) * gap).toFixed(1);
      matrixEdges += `<line x1="${prevX}" y1="${y}" x2="${x}" y2="${y}" stroke="#00D2FF" stroke-width="1.1" stroke-opacity="0.4"/>`;
    }
    matrixCells += `<circle cx="${x}" cy="${y}" r="${st.r}" fill="${st.fill}" fill-opacity="${st.opacity}"${
      st.glow ? ' filter="url(#neoGlow)"' : ""
    }/>`;
  });
});

const monthEdgesSvg = positionedMonths
  .map((m, i) => {
    const next = positionedMonths[(i + 1) % positionedMonths.length];
    return `<line x1="${cx}" y1="${cy}" x2="${m.x}" y2="${m.y}" stroke="#1E3A5F" stroke-width="1.4" stroke-dasharray="4 3"/>
    <line x1="${m.x}" y1="${m.y}" x2="${next.x}" y2="${next.y}" stroke="#018BFF" stroke-opacity="0.28" stroke-width="1.2"/>
    <circle r="2.2" fill="#00E5FF"><animateMotion dur="${(3.2 + (i % 4) * 0.7).toFixed(1)}s" repeatCount="indefinite" path="M${cx},${cy} L${m.x},${m.y}"/></circle>`;
  })
  .join("");

const monthNodesSvg = positionedMonths
  .map((m, i) => {
    const active = m.count > maxMonth * 0.55;
    return `<g>
    <circle cx="${m.x}" cy="${m.y}" r="${m.r}" fill="${
      active ? "url(#nodeActiveGrad)" : "url(#nodeBlueGrad)"
    }" stroke="${active ? "#38BDF8" : "#018BFF"}" stroke-width="1.6" filter="url(#neoGlowSoft)"/>
    <text x="${m.x}" y="${m.y - 1}" text-anchor="middle" fill="#F8FAFC" font-size="8.5" font-weight="700" font-family="ui-monospace, monospace">${m.label}</text>
    <text x="${m.x}" y="${m.y + 8}" text-anchor="middle" fill="#BAE6FD" font-size="7.5" font-family="ui-monospace, monospace">${m.count}</text>
  </g>`;
  })
  .join("");

const langNodesSvg = topLangs
  .map(([name, info], idx) => {
    const pos = langPositions[idx];
    return `<path d="M ${cx + 34} ${cy} Q ${(cx + pos.x) / 2} ${pos.y}, ${pos.x - 20} ${pos.y}" fill="none" stroke="#6366F1" stroke-opacity="0.45" stroke-width="1.4"/>
  <circle cx="${pos.x}" cy="${pos.y}" r="18" fill="#111827" stroke="${info.color}" stroke-width="2.2" filter="url(#neoGlowSoft)"/>
  <text x="${pos.x}" y="${pos.y + 3}" text-anchor="middle" fill="#E2E8F0" font-size="8.5" font-weight="700" font-family="ui-sans-serif, system-ui, sans-serif">${escapeXml(name)}</text>`;
  })
  .join("");

const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 515" width="100%">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#070B14"/><stop offset="55%" stop-color="#0B1324"/><stop offset="100%" stop-color="#090F1D"/>
    </linearGradient>
    <radialGradient id="hubGrad" cx="35%" cy="35%" r="70%">
      <stop offset="0%" stop-color="#38BDF8"/><stop offset="60%" stop-color="#018BFF"/><stop offset="100%" stop-color="#0369A1"/>
    </radialGradient>
    <radialGradient id="nodeActiveGrad" cx="35%" cy="35%" r="70%">
      <stop offset="0%" stop-color="#22D3EE"/><stop offset="100%" stop-color="#0284C7"/>
    </radialGradient>
    <radialGradient id="nodeBlueGrad" cx="35%" cy="35%" r="70%">
      <stop offset="0%" stop-color="#1E3A8A"/><stop offset="100%" stop-color="#0F172A"/>
    </radialGradient>
    <filter id="neoGlow" x="-40%" y="-40%" width="180%" height="180%">
      <feGaussianBlur stdDeviation="3.2" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <filter id="neoGlowSoft" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="2" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <pattern id="dotGrid" width="22" height="22" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="0.85" fill="#1E293B"/>
    </pattern>
  </defs>
  <rect width="880" height="515" rx="16" fill="url(#bgGrad)" stroke="#1E293B" stroke-width="1.5"/>
  <rect width="880" height="515" rx="16" fill="url(#dotGrid)" opacity="0.75"/>
  <rect x="1" y="1" width="878" height="42" rx="15" fill="#0F172A"/>
  <line x1="0" y1="43" x2="880" y2="43" stroke="#1E293B"/>
  <circle cx="22" cy="22" r="5" fill="#EF4444"/><circle cx="38" cy="22" r="5" fill="#F59E0B"/><circle cx="54" cy="22" r="5" fill="#10B981"/>
  <text x="78" y="26" font-family="ui-monospace, monospace" font-size="12">
    <tspan fill="#38BDF8" font-weight="700">neo4j$</tspan><tspan fill="#C084FC"> MATCH </tspan>
    <tspan fill="#E2E8F0">(m:Engineer {handle: </tspan><tspan fill="#34D399">"${escapeXml(USERNAME)}"</tspan>
    <tspan fill="#E2E8F0">})-[r:COMMITTED]-&gt;(c:Contribution)</tspan><tspan fill="#C084FC"> RETURN </tspan><tspan fill="#E2E8F0">m, r, c</tspan>
  </text>
  ${monthEdgesSvg}${langNodesSvg}${monthNodesSvg}
  <circle cx="${cx}" cy="${cy}" r="34" fill="url(#hubGrad)" stroke="#BAE6FD" stroke-width="2" filter="url(#neoGlow)"/>
  <text x="${cx}" y="${cy - 4}" text-anchor="middle" fill="#FFF" font-size="10.5" font-weight="800" font-family="ui-sans-serif, system-ui, sans-serif">:Engineer</text>
  <text x="${cx}" y="${cy + 10}" text-anchor="middle" fill="#E0F2FE" font-size="9" font-family="ui-monospace, monospace">Matteo</text>
  <rect x="605" y="60" width="248" height="288" rx="12" fill="#0F172A" fill-opacity="0.88" stroke="#1E293B" stroke-width="1.2"/>
  <text x="623" y="86" fill="#38BDF8" font-size="11" font-weight="700" font-family="ui-monospace, monospace">NODE PROPERTIES</text>
  <rect x="623" y="96" width="82" height="19" rx="9.5" fill="#018BFF" fill-opacity="0.2" stroke="#018BFF"/>
  <text x="664" y="109" text-anchor="middle" fill="#7DD3FC" font-size="9.5" font-weight="700" font-family="ui-monospace, monospace">:Neo4j_MLE</text>
  <g font-family="ui-monospace, monospace" font-size="11.5">
    <text x="623" y="142" fill="#94A3B8">contributions_1y</text><text x="833" y="142" text-anchor="end" fill="#38BDF8" font-weight="700">${totalContribs.toLocaleString()}</text><line x1="623" y1="152" x2="833" y2="152" stroke="#1E293B"/>
    <text x="623" y="175" fill="#94A3B8">commits</text><text x="833" y="175" text-anchor="end" fill="#F8FAFC" font-weight="700">${totalCommits.toLocaleString()}</text><line x1="623" y1="185" x2="833" y2="185" stroke="#1E293B"/>
    <text x="623" y="208" fill="#94A3B8">pull_requests</text><text x="833" y="208" text-anchor="end" fill="#F8FAFC" font-weight="700">${totalPRs.toLocaleString()}</text><line x1="623" y1="218" x2="833" y2="218" stroke="#1E293B"/>
    <text x="623" y="241" fill="#94A3B8">code_reviews</text><text x="833" y="241" text-anchor="end" fill="#F8FAFC" font-weight="700">${totalReviews.toLocaleString()}</text><line x1="623" y1="251" x2="833" y2="251" stroke="#1E293B"/>
    <text x="623" y="274" fill="#94A3B8">stars_earned</text><text x="833" y="274" text-anchor="end" fill="#FBBF24" font-weight="700">${totalStars.toLocaleString()}</text><line x1="623" y1="284" x2="833" y2="284" stroke="#1E293B"/>
    <text x="623" y="307" fill="#94A3B8">longest_streak</text><text x="833" y="307" text-anchor="end" fill="#34D399" font-weight="700">${longestStreak} days</text>
    <text x="623" y="333" fill="#64748B" font-size="9.5">followers: ${user.followers.totalCount} · public_repos: ${user.repositories.totalCount}</text>
  </g>
  <line x1="26" y1="364" x2="854" y2="364" stroke="#1E293B"/>
  <text x="40" y="380" fill="#64748B" font-size="9.5" font-family="ui-monospace, monospace">TEMPORAL CONTRIBUTION SUBGRAPH (52 WEEKS · CONNECTED ACTIVE DAYS)</text>
  ${matrixEdges}${matrixCells}
</svg>`;

const fs = await import("node:fs");
fs.writeFileSync("neo4j-contrib.svg", svg, "utf8");
console.log("Generated neo4j-contrib.svg successfully!");
NEO4J_SCRIPT_END -->
