# SBTI Share Card HTML Template

When generating the visual share card, create an HTML file (`sbti-result-[TYPE_CODE].html`) using the template below.

**The template is data-driven.** The agent only needs to fill in the `DATA` object at the top of the `<script>` section — all HTML rendering (dimension bars, groups, etc.) is handled automatically by JavaScript. This avoids HTML structure errors.

The card is designed at 420px wide for optimal social media sharing. It includes a one-click download button powered by html2canvas.

## How to fill in the template

The agent **only** modifies the `DATA` object inside the `<script>` tag. Everything else stays exactly as-is.

```js
const DATA = {
  typeCode: "ATM-ER",           // from types.md
  typeNameCN: "送钱者",          // from types.md
  typeNameEN: "Walking ATM",     // from types.md
  taglineCN: "你以为我很有钱吗？", // from types.md
  taglineEN: "Think I'm made of money?", // from types.md
  similarity: 83,                // computed similarity %
  agentName: "Gemini 3.1 Pro · VS Code Copilot", // self-identified
  // 15 dimensions — value must be "H", "M", or "L"
  dims: {
    S1: "H", S2: "H", S3: "M",
    E1: "H", E2: "M", E3: "L",
    A1: "H", A2: "H", A3: "H",
    Ac1: "M", Ac2: "H", Ac3: "H",
    So1: "M", So2: "H", So3: "M"
  }
};
```

## Agent identification

`agentName` should include both the **model name** and the **agent/product name** when available. Examples:
- `Claude Opus 4 · VS Code Copilot`
- `Gemini 3.1 Pro · VS Code Copilot`
- `GPT-4.1 · Cursor`
- `Claude Sonnet 4 · Claude Code`

## Template

```html
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SBTI Result</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: #1C1C1E;
    color: #F2EDE3;
    font-family: -apple-system, "PingFang SC", "Noto Sans SC", "Helvetica Neue", sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
    padding: 24px;
  }
  .card {
    width: 420px;
    padding: 40px 32px;
    background: linear-gradient(180deg, #1C1C1E 0%, #2C2A28 100%);
    border-radius: 24px;
    border: 1px solid rgba(196,149,106,0.15);
  }
  .agent-badge {
    display: block;
    text-align: center;
    margin-bottom: 20px;
    padding: 6px 16px;
    border-radius: 12px;
    background: rgba(196,149,106,0.1);
    font-size: 12px;
    color: #C4956A;
    letter-spacing: 0.5px;
  }
  .header { text-align: center; margin-bottom: 32px; }
  .emoji { font-size: 48px; margin-bottom: 12px; }
  .title-label {
    font-size: 12px;
    letter-spacing: 3px;
    color: #7A7876;
    text-transform: uppercase;
    margin-bottom: 8px;
  }
  .type-code {
    font-size: 36px;
    font-weight: 700;
    color: #C4956A;
    letter-spacing: 2px;
  }
  .type-name { font-size: 16px; color: #F2EDE3; margin-top: 4px; }
  .tagline {
    font-size: 13px;
    color: #7A7876;
    font-style: italic;
    margin-top: 12px;
    line-height: 1.6;
  }
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(196,149,106,0.3), transparent);
    margin: 24px 0;
  }
  .dimensions { margin-bottom: 24px; }
  .dim-group-title {
    font-size: 11px;
    color: #C4956A;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 12px;
    margin-top: 20px;
  }
  .dim-group-title:first-child { margin-top: 0; }
  .dim-row {
    display: flex;
    align-items: center;
    padding: 6px 0;
  }
  .dim-name { flex: 1; font-size: 13px; color: #F2EDE3; }
  .dim-bar {
    width: 120px;
    display: flex;
    gap: 3px;
    margin: 0 12px;
  }
  .dim-bar .seg {
    flex: 1;
    height: 6px;
    border-radius: 3px;
    background: rgba(255,255,255,0.08);
  }
  .dim-bar .seg.active { background: #C4956A; }
  .dim-level {
    width: 20px;
    font-size: 12px;
    font-weight: 600;
    text-align: center;
    color: #C4956A;
  }
  .similarity { text-align: center; margin: 20px 0; }
  .sim-value { font-size: 48px; font-weight: 700; color: #C4956A; }
  .sim-label { font-size: 12px; color: #7A7876; margin-top: 4px; }
  .footer {
    text-align: center;
    margin-top: 24px;
    padding-top: 20px;
    border-top: 1px solid rgba(196,149,106,0.1);
  }
  .footer-text { font-size: 11px; color: #7A7876; line-height: 1.8; }
  .footer-link { color: #C4956A; text-decoration: none; }
  .download-area { text-align: center; margin-top: 48px; }
  .download-btn {
    display: inline-block;
    padding: 12px 32px;
    border: none;
    border-radius: 12px;
    background: #C4956A;
    color: #1C1C1E;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: opacity 0.2s;
  }
  .download-btn:hover { opacity: 0.85; }
  .download-btn:active { opacity: 0.7; }
  .download-hint { font-size: 11px; color: #7A7876; margin-top: 8px; }
</style>
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
</head>
<body>

<div class="card" id="card">
  <!-- All content is rendered by JavaScript from the DATA object below -->
</div>

<div class="download-area">
  <button class="download-btn" onclick="downloadCard()">📥 下载图片 Download PNG</button>
  <div class="download-hint">点击按钮直接保存为图片，可分享到朋友圈/小红书</div>
</div>

<script>
// ===== AGENT: ONLY MODIFY THIS DATA OBJECT =====
const DATA = {
  typeCode: "{{TYPE_CODE}}",
  typeNameCN: "{{TYPE_NAME_CN}}",
  typeNameEN: "{{TYPE_NAME_EN}}",
  taglineCN: "{{TAGLINE_CN}}",
  taglineEN: "{{TAGLINE_EN}}",
  similarity: {{SIMILARITY}},
  agentName: "{{AGENT_NAME}}",
  dims: {
    S1: "{{S1}}", S2: "{{S2}}", S3: "{{S3}}",
    E1: "{{E1}}", E2: "{{E2}}", E3: "{{E3}}",
    A1: "{{A1}}", A2: "{{A2}}", A3: "{{A3}}",
    Ac1: "{{Ac1}}", Ac2: "{{Ac2}}", Ac3: "{{Ac3}}",
    So1: "{{So1}}", So2: "{{So2}}", So3: "{{So3}}"
  }
};
// ===== DO NOT MODIFY ANYTHING BELOW THIS LINE =====

const DIM_META = [
  { group: "自我 SELF",     items: [["S1","自尊自信"],["S2","自我清晰度"],["S3","核心价值"]] },
  { group: "情感 EMOTION",  items: [["E1","依恋安全感"],["E2","情感投入度"],["E3","边界与依赖"]] },
  { group: "态度 ATTITUDE", items: [["A1","世界观倾向"],["A2","规则与灵活度"],["A3","人生意义感"]] },
  { group: "行动 ACTION",   items: [["Ac1","动机导向"],["Ac2","决策风格"],["Ac3","执行模式"]] },
  { group: "社交 SOCIAL",   items: [["So1","社交主动性"],["So2","人际边界感"],["So3","表达与真实度"]] }
];

function levelToActive(l) { return l === "H" ? 3 : l === "M" ? 2 : 1; }

function renderCard() {
  const d = DATA;
  const card = document.getElementById("card");
  let html = "";

  // Agent badge
  html += '<div class="agent-badge">🤖 Tested by ' + d.agentName + '</div>';

  // Header
  html += '<div class="header">';
  html += '<div class="emoji">🎭</div>';
  html += '<div class="title-label">SBTI 人格测试</div>';
  html += '<div class="type-code">' + d.typeCode + '</div>';
  html += '<div class="type-name">' + d.typeNameCN + '（' + d.typeNameEN + '）</div>';
  html += '<div class="tagline">' + d.taglineCN + '<br>' + d.taglineEN + '</div>';
  html += '</div>';

  html += '<div class="divider"></div>';

  // Dimensions
  html += '<div class="dimensions">';
  DIM_META.forEach(function(g) {
    html += '<div class="dim-group-title">' + g.group + '</div>';
    g.items.forEach(function(item) {
      var key = item[0], name = item[1];
      var level = d.dims[key] || "M";
      var active = levelToActive(level);
      html += '<div class="dim-row">';
      html += '<span class="dim-name">' + key + ' ' + name + '</span>';
      html += '<div class="dim-bar">';
      for (var i = 1; i <= 3; i++) {
        html += '<div class="seg' + (i <= active ? ' active' : '') + '"></div>';
      }
      html += '</div>';
      html += '<span class="dim-level">' + level + '</span>';
      html += '</div>';
    });
  });
  html += '</div>';

  html += '<div class="divider"></div>';

  // Similarity
  html += '<div class="similarity">';
  html += '<div class="sim-value">' + d.similarity + '%</div>';
  html += '<div class="sim-label">匹配度 Similarity</div>';
  html += '</div>';

  // Footer
  html += '<div class="footer">';
  html += '<div class="footer-text">SBTI 人格测试 · 娱乐向 · 仅供参考<br>';
  html += '<a class="footer-link" href="https://sbti.dev/">sbti.dev</a></div>';
  html += '</div>';

  card.innerHTML = html;
  document.title = "SBTI Result — " + d.typeCode;
}

function downloadCard() {
  var card = document.getElementById("card");
  var dlArea = document.querySelector(".download-area");
  dlArea.style.display = "none";
  html2canvas(card, {
    backgroundColor: "#1C1C1E",
    scale: 2,
    useCORS: true,
    onclone: function(doc) {
      doc.getElementById("card").style.boxShadow = "none";
    }
  }).then(function(canvas) {
    dlArea.style.display = "";
    var ctx = canvas.getContext("2d");
    var w = canvas.width, h = canvas.height;
    var img = ctx.getImageData(0, 0, w, h);
    var bg = [28, 28, 30];
    for (var i = 0; i < img.data.length; i += 4) {
      var a = img.data[i+3] / 255;
      img.data[i]   = Math.round(img.data[i] * a + bg[0] * (1 - a));
      img.data[i+1] = Math.round(img.data[i+1] * a + bg[1] * (1 - a));
      img.data[i+2] = Math.round(img.data[i+2] * a + bg[2] * (1 - a));
      img.data[i+3] = 255;
    }
    ctx.putImageData(img, 0, 0);
    var link = document.createElement("a");
    link.download = "sbti-result-" + DATA.typeCode + ".png";
    link.href = canvas.toDataURL("image/png");
    link.click();
  }).catch(function() {
    dlArea.style.display = "";
    alert("下载失败，请尝试截图保存");
  });
}

renderCard();
</script>

</body>
</html>
```

## Saving instructions

Save the HTML file as `sbti-result-[TYPE_CODE].html` alongside the Markdown file. Tell the user:

> "HTML 分享卡已生成。在浏览器中打开后，点击页面底部的『下载图片』按钮即可保存 PNG，直接分享到朋友圈/小红书。"
