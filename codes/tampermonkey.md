## 浏览器文本屏蔽

`filter.user.json`

- 悬浮窗口，可缩小为一个圆
- 支持一键屏蔽和一键恢复

```javascript
// ==UserScript==
// @name         Text Filter
// @namespace    eofitg
// @version      1.1.0
// @description  独立屏蔽网页中的汉字、日文、英文、数字和符号
// @match        *://*/*
// @run-at       document-start
// @grant        GM_getValue
// @grant        GM_setValue
// ==/UserScript==

(() => {
    "use strict";

    const rules = [
        { name: "汉字", regex: /[\u3400-\u4DBF\u4E00-\u9FFF\uF900-\uFAFF]/u },
        { name: "日文", regex: /[\u3040-\u30FF\u31F0-\u31FF]/u },
        { name: "英文", regex: /[a-zA-Z]/u },
        { name: "数字", regex: /[0-9０-９]/u },
        { name: "符号", regex: /[^\p{L}\p{N}\s]/u }
    ];

    const enabled = rules.map((_, i) =>
        GM_getValue("filter_" + i, false)
    );

    const originals = new WeakMap();
    const modified = new Set();

    let panel;

    function shouldHide(char) {
        return rules.some((rule, i) =>
            enabled[i] && rule.regex.test(char)
        );
    }

    function filterText(text) {
        return Array.from(text).map(char =>
            shouldHide(char) ? "\u200B" : char
        ).join("");
    }

    function processNode(node) {
        if (!node || node.nodeType !== Node.TEXT_NODE) return;
        if (!node.nodeValue) return;

        const parent = node.parentElement;
        if (!parent || parent.closest(
            "script,style,noscript,textarea,input,select,option," +
            "button,[contenteditable=true],[data-text-filter-panel]"
        )) return;

        const original = originals.has(node)
            ? originals.get(node)
            : node.nodeValue;

        if (!Array.from(original).some(shouldHide)) {
            if (originals.has(node)) {
                node.nodeValue = original;
                originals.delete(node);
                modified.delete(node);
            }
            return;
        }

        if (!originals.has(node)) {
            originals.set(node, original);
            modified.add(node);
        }

        const result = filterText(original);

        if (node.nodeValue !== result) {
            node.nodeValue = result;
        }
    }

    function restoreAll() {
        for (const node of modified) {
            if (node.isConnected && originals.has(node)) {
                node.nodeValue = originals.get(node);
            }
        }

        modified.clear();
    }

    function scan(root = document.body) {
        if (!root) return;

        if (root.nodeType === Node.TEXT_NODE) {
            processNode(root);
            return;
        }

        const walker = document.createTreeWalker(
            root,
            NodeFilter.SHOW_TEXT
        );

        let node;
        while (node = walker.nextNode()) {
            processNode(node);
        }
    }

    // 创建控制面板
    function createPanel() {
        if (panel) return;

        panel = document.createElement("div");
        panel.dataset.textFilterPanel = "";

        panel.style.cssText = `
            position:fixed;
            right:12px;
            bottom:80px;
            z-index:2147483647;
            font:14px sans-serif;
        `;

        // 设置面板：默认隐藏
        const content = document.createElement("div");

        content.style.cssText = `
            display:none;
            width:175px;
            margin-bottom:8px;
            padding:12px;
            box-sizing:border-box;
            background:#222;
            color:white;
            border:1px solid #666;
            border-radius:12px;
            box-shadow:0 2px 12px #0006;
        `;

        // 标题
        const title = document.createElement("div");

        title.style.cssText = `
            display:flex;
            align-items:center;
            justify-content:space-between;
            margin-bottom:10px;
            font-weight:bold;
        `;

        const heading = document.createElement("span");
        heading.textContent = "Text Filter";

        // 关闭按钮
        const close = document.createElement("button");
        close.type = "button";
        close.textContent = "×";

        close.style.cssText = `
            border:0;
            background:transparent;
            color:white;
            font-size:24px;
            line-height:1;
            padding:0 4px;
        `;

        close.addEventListener("click", () => {
            content.style.display = "none";
        });

        title.append(heading, close);
        content.appendChild(title);

        // 字符开关
        rules.forEach((rule, i) => {
            const label = document.createElement("label");

            label.style.cssText = `
                display:flex;
                align-items:center;
                justify-content:space-between;
                padding:6px 0;
                color:white;
            `;

            const name = document.createElement("span");
            name.textContent = rule.name;

            const checkbox = document.createElement("input");
            checkbox.type = "checkbox";
            checkbox.checked = enabled[i];

            checkbox.addEventListener("change", () => {
                enabled[i] = checkbox.checked;
                GM_setValue("filter_" + i, enabled[i]);
                refresh();
            });

            label.append(name, checkbox);
            content.appendChild(label);
        });

        // 全部开关
        const buttons = document.createElement("div");

        buttons.style.cssText =
            "display:flex;gap:6px;margin-top:10px";

        function makeButton(text, callback) {
            const btn = document.createElement("button");

            btn.type = "button";
            btn.textContent = text;

            btn.style.cssText = `
                flex:1;
                padding:7px 2px;
                border:0;
                border-radius:6px;
                background:#555;
                color:white;
            `;

            btn.addEventListener("click", callback);
            return btn;
        }

        buttons.append(
            makeButton("全部屏蔽", () => setAll(true)),
            makeButton("全部恢复", () => setAll(false))
        );

        content.appendChild(buttons);

        // 悬浮按钮
        const toggle = document.createElement("button");

        toggle.type = "button";
        toggle.textContent = "文";
        toggle.title = "打开文字过滤设置";

        toggle.style.cssText = `
            display:block;
            width:42px;
            height:42px;
            margin-left:auto;
            border:1px solid #666;
            border-radius:50%;
            background:#222;
            color:white;
            font-size:18px;
            box-shadow:0 2px 8px #0006;
        `;

        toggle.addEventListener("click", () => {
            content.style.display =
                content.style.display === "none" ? "block" : "none";
        });

        panel.append(content, toggle);
        document.documentElement.appendChild(panel);
    }

    function setAll(value) {
        enabled.fill(value);

        enabled.forEach((v, i) =>
            GM_setValue("filter_" + i, v)
        );

        panel.querySelectorAll('input[type="checkbox"]')
            .forEach(checkbox => {
                checkbox.checked = value;
            });

        refresh();
    }

    function refresh() {
        restoreAll();
        scan();
    }

    // 监听动态网页内容
    const observer = new MutationObserver(records => {
        for (const record of records) {
            if (record.type === "characterData") {
                processNode(record.target);
            }

            for (const node of record.addedNodes) {
                scan(node);
            }
        }
    });

    function start() {
        createPanel();
        scan();

        observer.observe(document.body, {
            childList: true,
            characterData: true,
            subtree: true
        });
    }

    if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", start, {
            once: true
        });
    } else {
        start();
    }

})();
```