<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>Tyc个人数据库</title>
    <style>
        :root {
            --primary: #007AFF; /* iOS Blue */
            --bg: #F2F2F7;
            --white: #FFFFFF;
            --text-main: #1C1C1E;
            --text-sub: #8E8E93;
            --danger: #FF3B30;
            --success: #34C759;
            --border: #E5E5EA;
            --card-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", Arial, sans-serif;
            margin: 0; padding: 0;
            background-color: var(--bg);
            color: var(--text-main);
            /* 适配 iPhone 刘海屏 */
            padding-top: env(safe-area-inset-top);
            padding-bottom: env(safe-area-inset-bottom);
            -webkit-tap-highlight-color: transparent;
        }

        /* 通用 SVG 图标样式 */
        .icon { width: 20px; height: 20px; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; } /* 顶部导航栏 */
        .header {
            background-color: var(--white);
            height: 50px;
            padding: 0 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid var(--border);
        }
        .header h1 { font-size: 17px; font-weight: 600; margin: 0; }
        .header-btn {
            background: none; border: none; padding: 10px; margin: -10px; /* 增大点击热区 */
            color: var(--primary); font-size: 16px; cursor: pointer; display: flex; align-items: center;
        }

        /* 页面容器 */
        .view { display: none; padding: 15px; padding-bottom: 80px; animation: fadeEffect 0.2s ease-in-out; }
        .view.active { display: block; }
        @keyframes fadeEffect { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

        /* 首页网格 */
        .stats-card {
            background: var(--white); border-radius: 12px; padding: 20px; margin-bottom: 20px;
            box-shadow: var(--card-shadow); display: flex; align-items: center; justify-content: space-between;
        }
        .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
        .subject-card {
            background: var(--white); border-radius: 12px; padding: 15px 5px;
            text-align: center; box-shadow: var(--card-shadow); cursor: pointer;
            transition: background 0.1s;
        }
        .subject-card:active { background: #E5E5EA; }
        .subject-icon { font-size: 24px; display: block; margin-bottom: 8px; }
        .subject-name { font-size: 14px; font-weight: 500; } /* 列表页 */
        .search-bar {
            background: #E3E3E8; border-radius: 10px; padding: 8px 12px; display: flex; align-items: center; margin-bottom: 15px;
        }
        .search-bar input {
            border: none; background: transparent; width: 100%; font-size: 16px; margin-left: 8px; outline: none;
        }
        .item-card {
            background: var(--white); padding: 16px; margin-bottom: 12px; border-radius: 12px;
            box-shadow: var(--card-shadow); cursor: pointer;
        }
        .item-card h3 { margin: 0 0 6px 0; font-size: 17px; }
        .item-meta { display: flex; justify-content: space-between; color: var(--text-sub); font-size: 13px; }
        .tag { padding: 2px 8px; border-radius: 4px; background: #eee; font-size: 11px; }
        .tag.green { background: #E8F5E9; color: #2E7D32; }
        .tag.red { background: #FFEBEE; color: #C62828; }

        /* 编辑器 */
        .editor-section { background: var(--white); border-radius: 12px; padding: 5px 15px; margin-bottom: 15px; box-shadow: var(--card-shadow); }
        .input-group { padding: 12px 0; border-bottom: 1px solid var(--border); }
        .input-group:last-child { border-bottom: none; }
        .input-group label { display: block; font-size: 12px; color: var(--text-sub); margin-bottom: 4px; font-weight: 600; }
        .input-group input, .input-group textarea, .input-group select {
            width: 100%; border: none; font-size: 16px; font-family: inherit; padding: 0; outline: none; resize: none; background: transparent;
        }
        .input-group textarea { min-height: 80px; line-height: 1.5; } /* 按钮 */
        .fab {
            position: fixed; bottom: 30px; right: 20px;
            width: 56px; height: 56px; border-radius: 28px;
            background: var(--primary); color: white;
            display: flex; align-items: center; justify-content: center;
            box-shadow: 0 4px 12px rgba(0,122,255,0.3);
            border: none; z-index: 50;
        }
        .btn-block { width: 100%; padding: 14px; background: var(--primary); color: white; border: none; border-radius: 12px; font-size: 16px; font-weight: 600; margin-top: 10px; }
        .btn-outline { background: transparent; color: var(--primary); border: 1px solid var(--primary); }
        .btn-danger { background: var(--danger); color: white; }

        /* 云同步提示框 */
        .guide-box { background: #E8F1FF; padding: 15px; border-radius: 8px; font-size: 14px; color: #333; margin-bottom: 20px; line-height: 1.5; }
        
        /* 空状态 */
        .empty-state { text-align: center; color: var(--text-sub); padding: 40px 0; }
    </style>
</head>
<body>

    <!-- 1. 首页 -->
    <div id="view-home" class="view active">
        <div class="header">
            <h1>Tyc个人数据库</h1>
            <div style="display: flex; gap: 15px;">
                <button class="header-btn" onclick="switchView('cloud')">
                    <!-- 云图标 -->
                    <svg class="icon" viewBox="0 0 24 24"><path d="M18 10h-1.26A8 8 0 1 0 9 20h9a5 5 0 0 0 0-10z"></path></svg>
                </button>
                <button class="header-btn" onclick="switchView('settings')">
                    <!-- 设置图标 -->
                    <svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path></svg>
                </button>
            </div>
        </div><div style="padding-top:10px;">
            <div class="stats-card">
                <div>
                    <div style="font-size:13px; color:var(--text-sub)">已收录知识点</div>
                    <div style="font-size:28px; font-weight:700; color:var(--primary)" id="total-count">0</div>
                </div>
                <div style="text-align:right">
                    <div style="font-size:12px; color:var(--text-sub)">今日复习</div>
                    <div style="font-size:12px; color:var(--text-main); font-weight:600">坚持就是胜利</div>
                </div>
            </div>

            <div class="grid" id="subject-grid"></div>
        </div>
    </div>

    <!-- 2. 列表页 -->
    <div id="view-list" class="view">
        <div class="header">
            <button class="header-btn" onclick="switchView('home')">
                <svg class="icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"></polyline></svg> 返回
            </button>
            <h1 id="list-title">科目</h1>
            <div style="width:50px"></div>
        </div>

        <div style="margin-top:10px;">
            <div class="search-bar">
                <svg class="icon" style="width:16px; color:#999;" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
                <input type="text" id="search-input" placeholder="搜索知识点、题目、解析..." oninput="renderList()">
            </div>
            
            <div id="list-container"></div>
        </div><button class="fab" onclick="openEditor()">
            <svg class="icon" style="width:24px; height:24px; color:white;" viewBox="0 0 24 24"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
        </button>
    </div>

    <!-- 3. 编辑页 -->
    <div id="view-editor" class="view">
        <div class="header">
            <button class="header-btn" onclick="backToList()">取消</button>
            <h1 id="editor-title">新增</h1>
            <button class="header-btn" style="font-weight:600;" onclick="saveItem()">保存</button>
        </div>

        <div style="margin-top:15px;">
            <div class="editor-section">
                <div class="input-group">
                    <label>知识点标题</label>
                    <input type="text" id="edit-title" placeholder="例如：牛顿第二定律">
                </div>
                <div class="input-group" style="border:none">
                    <label>掌握状态</label>
                    <select id="edit-status">
                        <option value="0">🔴 复习中 ()</option>
                        <option value="1">🟢 已掌握 ()</option>
                    </select>
                </div>
            </div>

            <div class="editor-section">
                <div class="input-group">
                    <label>📖 1. 核心讲解</label>
                    <textarea id="edit-explain" placeholder="输入定义、公式、定理..."></textarea>
                </div>
                <div class="input-group">
                    <label>🏃 2. 练习题</label>
                    <textarea id="edit-exercise" placeholder="记录典型例题及解题思路..."></textarea>
                </div>
                <div class="input-group">
                    <label>⚠️ 3. 注意事项</label>
                    <textarea id="edit-note" placeholder="易错点提示..."></textarea>
                </div>
                <div class="input-group">
                    <label>💣 4. 常见陷阱</label>
                    <textarea id="edit-trap" placeholder="出题老师会怎么挖坑？"></textarea>
                </div>
                <div class="input-group" style="border:none">
                    <label>📝 5. 一句话总结</label>
                    <textarea id="edit-summary" placeholder="考前只看这一句..."></textarea>
                </div>
            </div><button id="btn-delete" class="btn-block btn-danger" onclick="deleteItem()" style="display:none; margin-bottom:30px;">删除此知识点</button>
        </div>
    </div>

    <!-- 4. 云同步页 -->
    <div id="view-cloud" class="view">
        <div class="header">
            <button class="header-btn" onclick="switchView('home')"><svg class="icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"></polyline></svg> 返回</button>
            <h1>云同步配置</h1>
            <div style="width:50px"></div>
        </div>
        
        <div style="margin-top:20px;">
            <div id="cloud-setup">
                <div class="guide-box">
              
                </div>
                <div class="editor-section">
                    <div class="input-group">
                        <label>Master Key (访问密钥)</label>
                        <input type="text" id="input-api-key" placeholder="$2b$10$..." style="font-family:monospace">
                    </div>
                    <div class="input-group" style="border:none">
                        <label>Bin ID (选填)</label>
                        <input type="text" id="input-bin-id" placeholder="同步ID..." style="font-family:monospace">
                    </div>
                </div>
                <button class="btn-block" onclick="initCloud()">💾 保存配置</button>
                <div style="text-align:center; margin-top:10px;">
                    <a href="https://jsonbin.io/login" target="_blank" style="color:var(--primary); text-decoration:none; font-size:14px;">去获取 Key &rarr;</a>
                </div>
            </div><div id="cloud-actions" style="display:none;">
                <div class="stats-card" style="display:block; text-align:center;">
                    <div style="color:var(--text-sub); font-size:12px;">当前连接 ID</div>
                    <div style="font-family:monospace; font-weight:bold; margin-top:5px; word-break:break-all;" id="display-bin-id"></div>
                </div>
                <button class="btn-block" onclick="uploadToCloud()" id="btn-upload">☁️ 上传：本机 ➔ 云端</button>
                <button class="btn-block btn-outline" onclick="downloadFromCloud()" id="btn-download">📥 下载：云端 ➔ 本机</button>
                <button class="btn-block btn-danger" onclick="logoutCloud()" style="margin-top:30px;">退出云配置</button>
            </div>
        </div>
    </div>

    <!-- 5. 设置页 -->
    <div id="view-settings" class="view">
        <div class="header">
             <button class="header-btn" onclick="switchView('home')"><svg class="icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"></polyline></svg> 返回</button>
            <h1>备份与恢复</h1>
            <div style="width:50px"></div>
        </div>
        <div style="padding-top:20px;">
            <div class="editor-section">
                <div style="padding:15px; font-size:14px; color:var(--text-sub)">
                    这是本地文件备份方式。建议每周导出一次，保存在微信文件传输助手或网盘中。
                </div>
            </div>
            <button class="btn-block" onclick="exportData()">📤 导出 JSON 文件</button>
            <button class="btn-block btn-outline" onclick="document.getElementById('file-input').click()">📥 导入 JSON 文件</button>
            <input type="file" id="file-input" style="display:none" accept=".json" onchange="importData(this)"> <div style="text-align:center; margin-top:50px; color:#ccc; font-size:12px;">
                Tyc System v3.0<br>Made for Gaokao
            </div>
        </div>
    </div>

    <script>
        // --- 核心逻辑 ---
        const SUBJECTS = ['语文', '数学', '英语', '物理', '化学', '生物', '历史', '地理', '政治'];
        const ICONS = ['📖','📐','🔤','⚡','🧪','🧬','🏺','🌍','🚩'];
        
        let db = JSON.parse(localStorage.getItem('tyc_data')) || [];
        let currentSubject = '';
        let currentEditId = null;
        let cloudConfig = JSON.parse(localStorage.getItem('tyc_cloud_config')) || { key: '', binId: '' };

        function init() {
            renderHome();
            updateStats();
            checkCloudState();
        }

        // 视图切换
        function switchView(viewName) {
            document.querySelectorAll('.view').forEach(el => el.classList.remove('active'));
            document.getElementById('view-' + viewName).classList.add('active');
            window.scrollTo(0, 0);
        }

        // 渲染首页
        function renderHome() {
            const grid = document.getElementById('subject-grid');
            grid.innerHTML = SUBJECTS.map((sub, index) => `
                <div class="subject-card" onclick="openList('${sub}')">
                    <span class="subject-icon">${ICONS[index]}</span>
                    <span class="subject-name">${sub}</span>
                </div>
            `).join('');
        }

        function updateStats() {
            document.getElementById('total-count').innerText = db.length;
        }  // 列表逻辑
        function openList(subject) {
            currentSubject = subject;
            document.getElementById('list-title').innerText = subject;
            document.getElementById('search-input').value = '';
            renderList();
            switchView('list');
        }

        function renderList() {
            const container = document.getElementById('list-container');
            const term = document.getElementById('search-input').value.toLowerCase().trim();
            
            // 修复1：搜索功能升级，支持搜索所有字段
            const filtered = db.filter(item => {
                if (item.subject !== currentSubject) return false;
                if (!term) return true;
                // 全文检索逻辑
                const content = (item.title + item.explain + item.exercise + item.note + item.trap + item.summary).toLowerCase();
                return content.includes(term);
            });

            if(filtered.length === 0) {
                container.innerHTML = `<div class="empty-state">
                    <svg class="icon" style="width:48px;height:48px;color:#ccc;margin-bottom:10px;" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>
                    <br>暂无内容，点击右下角 + 添加
                </div>`;
                return;
            }

            container.innerHTML = filtered.map(item => `
                <div class="item-card" onclick="openEditor(${item.id})">
                    <h3>${item.title}</h3>
                    <div class="item-meta">
                        <span>${item.summary ? item.summary.substr(0, 18)+'...' : '暂无总结'}</span>
                        <span class="tag ${item.status==1 ? 'green' : 'red'}">${item.status==1 ? '已掌握' : '复习中'}</span>
                    </div>
                </div>
            `).join('');
        }// 编辑器逻辑
        function openEditor(id = null) {
            currentEditId = id;
            if(id) {
                const item = db.find(i => i.id === id);
                document.getElementById('editor-title').innerText = '编辑';
                document.getElementById('edit-title').value = item.title;
                ['explain','exercise','note','trap','summary'].forEach(k => document.getElementById('edit-'+k).value = item[k]||'');
                document.getElementById('edit-status').value = item.status||0;
                document.getElementById('btn-delete').style.display = 'block';
            } else {
                document.getElementById('editor-title').innerText = '新增';
                document.querySelectorAll('#view-editor input, #view-editor textarea').forEach(e => e.value = '');
                document.getElementById('edit-status').value = 0;
                document.getElementById('btn-delete').style.display = 'none';
            }
            switchView('editor');
        }

        function backToList() { switchView('list'); }

        function saveItem() {
            const title = document.getElementById('edit-title').value.trim();
            if(!title) { alert('请至少填写标题！'); return; }

            const newItem = {
                id: currentEditId || Date.now(),
                subject: currentSubject,
                title: title,
                explain: document.getElementById('edit-explain').value,
                exercise: document.getElementById('edit-exercise').value,
                note: document.getElementById('edit-note').value,trap: document.getElementById('edit-trap').value,
                summary: document.getElementById('edit-summary').value,
                status: document.getElementById('edit-status').value,
                updated: new Date().toISOString()
            };

            if(currentEditId) {
                const idx = db.findIndex(i => i.id === currentEditId);
                db[idx] = newItem;
            } else {
                db.unshift(newItem);
            }

            localStorage.setItem('tyc_data', JSON.stringify(db));
            updateStats();
            backToList();
            renderList();
        }

        function deleteItem() {
            if(confirm('⚠️ 确定要删除这个知识点吗？无法撤销。')) {
                db = db.filter(i => i.id !== currentEditId);
                localStorage.setItem('tyc_data', JSON.stringify(db));
                updateStats();
                backToList();
                renderList();
            }
        }

        // --- 云同步逻辑 ---
        function checkCloudState() {
            if(cloudConfig.key) {
                document.getElementById('cloud-setup').style.display = 'none';
                document.getElementById('cloud-actions').style.display = 'block';
                document.getElementById('display-bin-id').innerText = cloudConfig.binId || '未初始化';
                document.getElementById('input-api-key').value = cloudConfig.key;
                document.getElementById('input-bin-id').value = cloudConfig.binId;
            } else {
                document.getElementById('cloud-setup').style.display = 'block';
                document.getElementById('cloud-actions').style.display = 'none';
            }
        } async function initCloud() {
            const key = document.getElementById('input-api-key').value.trim();
            let binId = document.getElementById('input-bin-id').value.trim();
            
            if(!key) { alert('Master Key 不能为空'); return; }

            // 如果没有 Bin ID，尝试创建新的
            if(!binId) {
                if(!confirm('未填写 Bin ID，将创建新的云端空间，继续吗？')) return;
                try {
                    const res = await fetch('https://api.jsonbin.io/v3/b', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json', 'X-Master-Key': key, 'X-Bin-Name': 'Tyc_Backup' },
                        body: JSON.stringify(db)
                    });
                    const data = await res.json();
                    if(!res.ok) throw new Error(data.message || '创建失败');
                    binId = data.metadata.id;
                    alert('✅ 初始化成功！\n请务必记下您的 Bin ID (已自动填入)。');
                } catch(e) {
                    alert('❌ 错误: ' + e.message); return;
                }
            }

            cloudConfig = { key, binId };
            localStorage.setItem('tyc_cloud_config', JSON.stringify(cloudConfig));
            checkCloudState();
        }

        async function uploadToCloud() {
            const btn = document.getElementById('btn-upload');
            btn.innerText = '⏳ 上传中...';
            try {
                await fetch(`https://api.jsonbin.io/v3/b/${cloudConfig.binId}`, {
                    method: 'PUT',
                    headers: { 'Content-Type': 'application/json', 'X-Master-Key': cloudConfig.key },
                    body: JSON.stringify(db)
                });
                alert('✅ 上传成功！');
            } catch(e) { alert('❌ 上传失败: ' + e.message); }
            btn.innerText = '☁️ 上传：本机 ➔ 云端';
        }async function downloadFromCloud() {
            if(!confirm('这将覆盖本机现有数据，确定吗？')) return;
            const btn = document.getElementById('btn-download');
            btn.innerText = '⏳ 下载中...';
            try {
                const res = await fetch(`https://api.jsonbin.io/v3/b/${cloudConfig.binId}/latest`, {
                    method: 'GET',
                    headers: { 'X-Master-Key': cloudConfig.key }
                });
                const data = await res.json();
                if(!res.ok) throw new Error('下载失败');
                db = data.record;
                localStorage.setItem('tyc_data', JSON.stringify(db));
                updateStats();
                alert('✅ 同步成功！');
                switchView('home');
            } catch(e) { alert('❌ 错误: ' + e.message); }
            btn.innerText = '📥 下载：云端 ➔ 本机';
        }

        function logoutCloud() {
            if(confirm('确定退出吗？Key 将从本机移除。')) {
                localStorage.removeItem('tyc_cloud_config');
                cloudConfig = { key: '', binId: '' };
                checkCloudState();
            }
        }

        // --- 导出导入 ---
        function exportData() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(db));
            const a = document.createElement('a');
            a.href = dataStr; a.download = "Tyc_Backup_" + new Date().toISOString().slice(0,10) + ".json";
            document.body.appendChild(a); a.click(); a.remove();
        }

        function importData(input) {
            const file = input.files[0];
            if(!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const json = JSON.parse(e.target.result);
                    if(confirm(`检测到 ${json.length} 条数据，确认覆盖？`)) {
                        db = json;
                        localStorage.setItem('tyc_data', JSON.stringify(db));
                        updateStats();
                        alert('导入成功');
                        switchView('home');
                    }
                } catch(e) { alert('文件格式错误'); }
            };
            reader.readAsText(file);
        }

        init();
    </script>
</body>
</html>
