<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brawl Escola - Plataforma Gamificada</title>
<style>
:root {
    --primary: #f39c12;
    --primary-dark: #c9770a;
    --secondary: #1b263b;
    --dark: #0d1b2a;
    --light: #f4f5f7;
    --accent: #e74c3c;
    --success: #2ecc71;
    --gold: #ffd700;
    --silver: #c0c0c0;
    --bronze: #cd7f32;
    --card-bg: #1e293b;
    --card-bg-2: #16213a;
}

* { box-sizing: border-box; }

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: radial-gradient(circle at top, #14273f 0%, var(--dark) 60%);
    color: #fff;
    margin: 0;
    padding: 0;
    min-height: 100vh;
}

header {
    background: linear-gradient(135deg, var(--secondary), var(--dark));
    padding: 14px 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 4px solid var(--primary);
    flex-wrap: wrap;
    gap: 10px;
}

.logo {
    font-size: 22px;
    font-weight: 900;
    color: var(--primary);
    text-transform: uppercase;
    letter-spacing: 1px;
    display: flex;
    align-items: center;
    gap: 8px;
}

.user-stats {
    display: flex;
    gap: 12px;
    font-weight: bold;
    font-size: 13px;
    align-items: center;
    flex-wrap: wrap;
}

.mini-avatar {
    width: 42px; height: 42px; border-radius: 50%; overflow: hidden;
    border: 2px solid #fff; flex-shrink: 0; background: #0f172a;
    display: flex; align-items: center; justify-content: center;
}
.mini-avatar svg { width: 130%; height: 130%; }

.stat-badge {
    background: rgba(255, 255, 255, 0.08);
    padding: 7px 14px;
    border-radius: 20px;
    border: 1px solid var(--primary);
    white-space: nowrap;
}

.role-badge {
    padding: 5px 12px;
    border-radius: 20px;
    font-size: 11px;
    text-transform: uppercase;
    font-weight: 900;
    letter-spacing: 0.5px;
}
.role-escola { background: var(--accent); }
.role-professor { background: #8e44ad; }
.role-aluno { background: var(--primary); color: var(--dark); }

/* LOGIN SCREEN */
#loginScreen {
    max-width: 480px;
    margin: 60px auto;
    padding: 30px;
    background: var(--card-bg);
    border-radius: 16px;
    border: 1px solid #334155;
    text-align: center;
}
#loginScreen h1 { color: var(--primary); margin-top: 0; }
#loginScreen p { color: #94a3b8; font-size: 14px; }
.login-user-list { display: flex; flex-direction: column; gap: 10px; margin-top: 20px; }
.login-user-item {
    display: flex; align-items: center; gap: 12px;
    background: var(--card-bg-2); border: 1px solid #334155;
    border-radius: 10px; padding: 8px 14px; cursor: pointer; text-align: left;
    transition: 0.15s;
}
.login-user-item:hover { border-color: var(--primary); background: #1c2c47; }
.login-user-item .name { font-weight: bold; }
.login-user-item .meta { font-size: 12px; color: #94a3b8; }

.container { max-width: 1200px; margin: 30px auto; padding: 0 20px; }

.tabs { display: flex; gap: 10px; margin-bottom: 25px; flex-wrap: wrap; }
.tab-btn {
    background: var(--secondary); color: #fff; border: none; padding: 12px 20px;
    font-size: 14px; font-weight: bold; border-radius: 8px; cursor: pointer; transition: 0.2s;
}
.tab-btn.active, .tab-btn:hover { background: var(--primary); color: var(--dark); }
.tab-btn.admin-tab { background: #7f1d1d; }
.tab-btn.admin-tab.active, .tab-btn.admin-tab:hover { background: var(--accent); color: #fff; }

.subtabs { display: flex; gap: 8px; margin-bottom: 20px; flex-wrap: wrap; }
.subtab-btn {
    background: #0f172a; color: #cbd5e1; border: 1px solid #334155; padding: 8px 16px;
    font-size: 13px; font-weight: bold; border-radius: 20px; cursor: pointer; transition: 0.2s;
}
.subtab-btn.active, .subtab-btn:hover { background: var(--accent); border-color: var(--accent); color: #fff; }
.subsection { display: none; }
.subsection.active { display: block; animation: fadeIn 0.2s ease; }

.section-content { display: none; }
.section-content.active { display: block; animation: fadeIn 0.25s ease; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

.card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; margin-bottom: 25px; }
.game-card { background: var(--card-bg); border-radius: 12px; padding: 20px; border: 1px solid #334155; box-shadow: 0 4px 6px rgba(0,0,0,0.3); }
.game-card h3 { margin-top: 0; color: var(--primary); }
.game-card.locked { opacity: 0.55; }

.section-title { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; margin-bottom: 15px; }
.class-selector { padding: 8px 12px; border-radius: 8px; border: 1px solid #334155; background: #0f172a; color: #fff; font-weight: bold; }

.form-group { margin-bottom: 15px; }
.form-group label { display: block; margin-bottom: 5px; font-size: 13px; color: #cbd5e1; }
.form-group input, .form-group select {
    width: 100%; padding: 10px; border-radius: 6px;
    border: 1px solid #334155; background: #0f172a; color: #fff; box-sizing: border-box;
}
.checkbox-row { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; font-size: 13px; }
.checkbox-row input { width: auto; }

.btn-action { background: var(--success); color: white; border: none; padding: 10px 15px; border-radius: 6px; font-weight: bold; cursor: pointer; width: 100%; transition: 0.2s; }
.btn-action:hover { opacity: 0.9; }
.btn-buy { background: var(--accent); color: white; border: none; padding: 10px 15px; border-radius: 6px; font-weight: bold; cursor: pointer; width: 100%; }
.btn-buy:hover { opacity: 0.9; }
.btn-secondary { background: #334155; color: #fff; border: none; padding: 8px 12px; border-radius: 6px; font-weight: bold; cursor: pointer; font-size: 12px; }
.btn-danger { background: var(--accent); color: #fff; border: none; padding: 6px 10px; border-radius: 6px; font-weight: bold; cursor: pointer; font-size: 12px; }

.podium-tag { display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 11px; font-weight: 900; color: var(--dark); }
.tag-ouro { background: var(--gold); }
.tag-prata { background: var(--silver); }
.tag-bronze { background: var(--bronze); color: #fff; }

.notification {
    position: fixed; bottom: 20px; right: 20px; background: var(--success); color: white;
    padding: 15px 25px; border-radius: 8px; font-weight: bold; box-shadow: 0 4px 12px rgba(0,0,0,0.5);
    display: none; z-index: 1000; max-width: 320px;
}

table { width: 100%; border-collapse: collapse; background: var(--card-bg); border-radius: 8px; overflow: hidden; }
th, td { padding: 10px 12px; text-align: left; border-bottom: 1px solid #334155; font-size: 13px; vertical-align: middle; }
th { background: #111827; color: var(--primary); }
tr.you-row { background: rgba(243,156,18,0.12); }
td .mini-avatar { width: 30px; height: 30px; display: inline-flex; vertical-align: middle; margin-right: 6px; }

.empty-state { color: #64748b; font-style: italic; padding: 20px; text-align: center; }
.divider { border: none; border-top: 1px solid #334155; margin: 20px 0; }

/* STAT / OVERVIEW CARDS */
.stat-overview-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 14px; margin-bottom: 25px; }
.stat-overview-card {
    background: linear-gradient(145deg, var(--card-bg), var(--card-bg-2));
    border: 1px solid #334155; border-radius: 12px; padding: 16px; text-align: center;
}
.stat-overview-card .num { font-size: 28px; font-weight: 900; color: var(--primary); }
.stat-overview-card .lbl { font-size: 12px; color: #94a3b8; margin-top: 4px; }

/* ===== AVATAR BUILDER (estilo "Brawl Pass reveal") ===== */
.avatar-builder-wrap { display: grid; grid-template-columns: 320px 1fr; gap: 24px; align-items: start; }
@media (max-width: 800px) { .avatar-builder-wrap { grid-template-columns: 1fr; } }

.avatar-card {
    background: linear-gradient(160deg, #1a3a8f 0%, #0a1f5c 55%, #061238 100%);
    border-radius: 18px; padding: 26px 18px 18px 18px; text-align: center;
    border: 2px solid #2a4fd6; position: relative; overflow: hidden;
}
.avatar-card::before {
    content: ''; position: absolute; inset: 0;
    background: radial-gradient(circle at 50% 30%, rgba(255,255,255,0.15), transparent 60%);
}
.avatar-card-stage { position: relative; z-index: 1; width: 220px; height: 240px; margin: 0 auto; }
.avatar-card-stage svg { width: 100%; height: 100%; filter: drop-shadow(0 8px 14px rgba(0,0,0,0.4)); }
.avatar-name-banner {
    position: relative; z-index: 1; margin-top: 14px; background: #0d1b2a;
    border: 2px solid var(--primary); border-radius: 8px; padding: 8px 14px;
    font-weight: 900; letter-spacing: 0.5px; font-size: 16px; color: var(--primary);
    text-transform: uppercase;
}
.avatar-stat-row { position: relative; z-index: 1; display: flex; justify-content: center; gap: 8px; margin-top: 12px; flex-wrap: wrap; }
.avatar-stat-chip {
    background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.25);
    border-radius: 20px; padding: 5px 12px; font-size: 12px; font-weight: bold;
}

.builder-panel { background: var(--card-bg); border: 1px solid #334155; border-radius: 12px; padding: 20px; }
.builder-section { margin-bottom: 18px; }
.builder-section > label { display: block; font-size: 13px; color: #cbd5e1; margin-bottom: 8px; font-weight: bold; }
.option-row { display: flex; gap: 8px; flex-wrap: wrap; }
.style-btn {
    background: #0f172a; border: 2px solid #334155; color: #cbd5e1; border-radius: 8px;
    padding: 8px 12px; cursor: pointer; font-size: 12px; font-weight: bold; transition: 0.15s;
}
.style-btn:hover { border-color: #64748b; }
.style-btn.selected { border-color: var(--primary); background: #24314f; color: #fff; }
.swatch {
    width: 30px; height: 30px; border-radius: 50%; cursor: pointer; border: 2px solid transparent;
    transition: 0.15s;
}
.swatch:hover { transform: scale(1.1); }
.swatch.selected { border-color: #fff; box-shadow: 0 0 0 2px var(--primary); }
.color-picker-inline { display: flex; align-items: center; gap: 10px; margin-top: 8px; }
.color-picker-inline input[type=color] { width: 40px; height: 30px; border: none; border-radius: 6px; background: none; cursor: pointer; padding: 0; }
</style>
</head>
<body>

<!-- LOGIN SCREEN -->
<div id="loginScreen">
    <h1>⚡ Brawl Escola</h1>
    <p>Entre com seu usuário e senha cadastrados pela Escola/Admin.</p>
    <div style="text-align:left;">
        <div class="form-group">
            <label>Usuário:</label>
            <input type="text" id="loginUsername" placeholder="Digite seu usuário" onkeypress="if(event.key==='Enter') document.getElementById('loginPassword').focus()">
        </div>
        <div class="form-group">
            <label>Senha:</label>
            <input type="password" id="loginPassword" placeholder="Digite sua senha" onkeypress="if(event.key==='Enter') attemptLogin()">
        </div>
    </div>
    <div id="loginError" style="color:#e74c3c; font-size:13px; margin-bottom:12px; display:none;"></div>
    <button class="btn-action" onclick="attemptLogin()">Entrar</button>

    <details style="margin-top:22px; text-align:left; color:#94a3b8; font-size:12px;">
        <summary style="cursor:pointer; color:var(--primary); font-weight:bold;">Contas de demonstração</summary>
        <div class="login-user-list" id="loginUserList" style="margin-top:10px;"></div>
    </details>
</div>

<!-- APP -->
<div id="app" style="display:none;">
    <header>
        <div class="logo">⚡ Brawl Escola</div>
        <div class="user-stats">
            <div class="mini-avatar" id="headerAvatarBadge"></div>
            <div><span id="headerUserName" style="font-weight:bold;"></span><br>
                <span class="role-badge" id="headerRoleBadge"></span>
            </div>
            <div class="stat-badge" id="trophyBadgeWrap">🏆 Troféus: <span id="trophies">0</span></div>
            <div class="stat-badge" id="gemBadgeWrap">💎 Gemas: <span id="gems">0</span></div>
            <button class="btn-secondary" onclick="logout()">Sair</button>
        </div>
    </header>

    <div class="container">
        <div class="tabs" id="tabsBar"></div>

        <!-- MISSÕES -->
        <div id="missions" class="section-content">
            <div class="section-title">
                <h2 style="margin:0;">🎯 Missões</h2>
                <div id="missionsClassSelectorWrap"></div>
            </div>
            <div id="missionCreateFormWrap"></div>
            <div class="card-grid" id="missionsContainer"></div>
        </div>

        <!-- LOJA E PRÊMIOS (visualização / resgate) -->
        <div id="shop" class="section-content">
            <h2>🏪 Loja do Brawler & Prêmios de Pódio</h2>
            <h3 style="color:#cbd5e1;">Prêmios de Pódio (Ouro 🥇 / Prata 🥈 / Bronze 🥉)</h3>
            <div class="card-grid" id="podiumContainer"></div>
            <hr class="divider">
            <h3 style="color:#cbd5e1;">Resgate com Gemas 💎</h3>
            <div class="card-grid" id="shopContainer"></div>
        </div>

        <!-- RANKING -->
        <div id="ranking" class="section-content">
            <div class="section-title">
                <h2 style="margin:0;">📊 Ranking da Turma</h2>
                <div id="rankingClassSelectorWrap"></div>
            </div>
            <div class="game-card"><table id="rankingTable"></table></div>
        </div>

        <!-- AVATAR -->
        <div id="avatar" class="section-content">
            <h2>🎨 Personalize seu Brawler</h2>
            <div class="avatar-builder-wrap">
                <div class="avatar-card">
                    <div class="avatar-card-stage" id="avatarStage"></div>
                    <div class="avatar-name-banner" id="avatarNameBanner">Aluno</div>
                    <div class="avatar-stat-row" id="avatarStatRow"></div>
                </div>
                <div class="builder-panel">
                    <div class="form-group">
                        <label>Nome do Brawler:</label>
                        <input type="text" id="brawlerNameInput">
                    </div>

                    <div class="builder-section">
                        <label>Tom de Pele:</label>
                        <div class="option-row" id="skinSwatches"></div>
                    </div>

                    <div class="builder-section">
                        <label>Estilo de Cabelo:</label>
                        <div class="option-row" id="hairStyleButtons"></div>
                        <div class="color-picker-inline">
                            <span style="font-size:12px;color:#94a3b8;">Cor do cabelo:</span>
                            <input type="color" id="hairColorPicker" onchange="onHairColorChange()">
                        </div>
                    </div>

                    <div class="builder-section">
                        <label>Estilo de Roupa:</label>
                        <div class="option-row" id="outfitStyleButtons"></div>
                        <div class="color-picker-inline">
                            <span style="font-size:12px;color:#94a3b8;">Cor da roupa:</span>
                            <input type="color" id="outfitColorPicker" onchange="onOutfitColorChange()">
                        </div>
                    </div>

                    <div class="builder-section">
                        <label>Acessório:</label>
                        <div class="option-row" id="accessoryButtons"></div>
                    </div>

                    <button class="btn-action" onclick="saveAvatar()">Salvar Avatar</button>
                </div>
            </div>
        </div>

        <!-- PAINEL ADMIN (ESCOLA) -->
        <div id="admin" class="section-content">
            <h2>⚙️ Painel do Administrador — Gerenciar Sistema</h2>
            <div class="subtabs" id="adminSubtabs"></div>

            <!-- VISÃO GERAL -->
            <div id="admin-overview" class="subsection">
                <div class="stat-overview-grid" id="adminOverviewGrid"></div>
                <div class="game-card">
                    <h3>Sobre o Painel</h3>
                    <p style="color:#cbd5e1; font-size:13px;">Aqui a Escola/Admin controla toda a plataforma: turmas, usuários e suas permissões, missões de todas as turmas, e os prêmios de pódio e da loja. Professores só gerenciam missões da própria turma pela aba "Missões".</p>
                </div>
            </div>

            <!-- TURMAS -->
            <div id="admin-classes" class="subsection">
                <div class="card-grid">
                    <div class="game-card">
                        <h3>Criar Nova Turma</h3>
                        <div class="form-group">
                            <label>Nome da Turma:</label>
                            <input type="text" id="adminNewClassName" placeholder="Ex: 8º Ano C">
                        </div>
                        <button class="btn-action" onclick="adminAddClass()">Criar Turma</button>
                    </div>
                </div>
                <div class="game-card"><table id="adminClassesTable"></table></div>
            </div>

            <!-- USUÁRIOS -->
            <div id="admin-users" class="subsection">
                <div class="card-grid">
                    <div class="game-card">
                        <h3>Cadastrar Novo Usuário</h3>
                        <div class="form-group">
                            <label>Tipo de Usuário:</label>
                            <select id="adminUserType" onchange="toggleAdminUserClassField()">
                                <option value="aluno">Aluno</option>
                                <option value="professor">Professor</option>
                                <option value="escola">Escola / Admin</option>
                            </select>
                        </div>
                        <div class="form-group" id="adminUserClassFieldWrap">
                            <label>Turma:</label>
                            <select id="adminUserClass"></select>
                        </div>
                        <div class="form-group">
                            <label>Nome Completo:</label>
                            <input type="text" id="adminUserName" placeholder="Nome do usuário">
                        </div>
                        <div class="form-group">
                            <label>Usuário (login):</label>
                            <input type="text" id="adminUserUsername" placeholder="Ex: joao.silva">
                        </div>
                        <div class="form-group">
                            <label>Senha:</label>
                            <input type="text" id="adminUserPassword" placeholder="Defina uma senha">
                        </div>
                        <p style="font-size:12px;color:#94a3b8;margin:0 0 6px 0;">Permissões iniciais:</p>
                        <div class="checkbox-row"><input type="checkbox" id="permView" checked> <label style="margin:0;">Pode visualizar missões</label></div>
                        <div class="checkbox-row"><input type="checkbox" id="permEdit"> <label style="margin:0;">Pode editar/criar missões</label></div>
                        <div class="checkbox-row"><input type="checkbox" id="permParticipate" checked> <label style="margin:0;">Pode participar das missões</label></div>
                        <button class="btn-action" onclick="adminAddUser()">Criar Usuário</button>
                    </div>
                </div>
                <h3 style="color:#cbd5e1;">Usuários Cadastrados</h3>
                <div class="game-card"><table id="adminUsersTable"></table></div>
            </div>

            <!-- MISSÕES (TODAS) -->
            <div id="admin-missions" class="subsection">
                <p class="hint" style="color:#94a3b8;">Visão geral de todas as missões, de todas as turmas. Como Escola/Admin, você pode remover qualquer missão.</p>
                <div class="game-card"><table id="adminMissionsTable"></table></div>
            </div>

            <!-- PRÊMIOS E LOJA -->
            <div id="admin-shop" class="subsection">
                <div class="card-grid">
                    <div class="game-card">
                        <h3>Configurar Prêmio de Pódio</h3>
                        <div class="form-group">
                            <label>Tipo de Pódio:</label>
                            <select id="adminPodiumType">
                                <option value="ouro">🥇 Ouro (1º Lugar)</option>
                                <option value="prata">🥈 Prata (2º Lugar)</option>
                                <option value="bronze">🥉 Bronze (3º Lugar)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Descrição do Prêmio (eletrônico / brinde):</label>
                            <input type="text" id="adminPodiumPrize" placeholder="Ex: Smartband / Fone Bluetooth">
                        </div>
                        <button class="btn-action" onclick="adminAddPodiumPrize()">Salvar Prêmio</button>
                    </div>
                    <div class="game-card">
                        <h3>Adicionar Item de Resgate (Cantina/Brindes)</h3>
                        <div class="form-group">
                            <label>Nome do item:</label>
                            <input type="text" id="newShopItemName" placeholder="Ex: Vale Pipoca na Cantina">
                        </div>
                        <div class="form-group">
                            <label>Custo em Gemas:</label>
                            <input type="number" id="newShopItemCost" value="100">
                        </div>
                        <button class="btn-action" onclick="adminAddShopItem()">Adicionar ao Cardápio</button>
                    </div>
                </div>
                <h3 style="color:#cbd5e1;">Prêmios de Pódio Atuais</h3>
                <div class="card-grid" id="adminPodiumContainer"></div>
                <h3 style="color:#cbd5e1;">Itens da Loja Atuais</h3>
                <div class="card-grid" id="adminShopItemsContainer"></div>
            </div>
        </div>
    </div>
</div>

<div id="notification" class="notification">Notificação</div>

<script>
/* ===================== AVATAR ENGINE (SVG em camadas, design original) ===================== */
const SKIN_TONES = ['#ffe0bd', '#f2c299', '#e0ac69', '#c68642', '#8d5524', '#5a3825'];
const HAIR_COLORS = ['#2c1b0f', '#5a3825', '#8d5b2d', '#c9a227', '#e74c3c', '#8e44ad', '#2980b9', '#ecf0f1'];
const OUTFIT_COLORS = ['#e74c3c', '#f39c12', '#2ecc71', '#2980b9', '#8e44ad', '#1b263b', '#c0392b', '#16a085'];

const HAIR_STYLES = [
    { id: 'careca', label: 'Careca' },
    { id: 'curto', label: 'Curto' },
    { id: 'espetado', label: 'Espetado' },
    { id: 'moicano', label: 'Moicano' },
    { id: 'longo', label: 'Comprido' },
];

const OUTFIT_STYLES = [
    { id: 'camiseta', label: 'Camiseta' },
    { id: 'jaqueta', label: 'Jaqueta' },
    { id: 'moletom', label: 'Moletom' },
    { id: 'armadura', label: 'Armadura' },
];

const ACCESSORIES = [
    { id: 'nenhum', label: 'Nenhum', emoji: null },
    { id: 'chapeu', label: 'Chapéu', emoji: '🎩', x: 100, y: 42, size: 40 },
    { id: 'oculos', label: 'Óculos', emoji: '😎', x: 100, y: 92, size: 34 },
    { id: 'bone', label: 'Boné', emoji: '🧢', x: 100, y: 44, size: 42 },
    { id: 'headset', label: 'Headset', emoji: '🎧', x: 100, y: 78, size: 58 },
    { id: 'coroa', label: 'Coroa', emoji: '👑', x: 100, y: 34, size: 34 },
    { id: 'estrela', label: 'Estrela', emoji: '⭐', x: 148, y: 55, size: 24 },
];

function shadeColor(hex, percent) {
    hex = hex.replace('#', '');
    if (hex.length === 3) hex = hex.split('').map(c => c + c).join('');
    const num = parseInt(hex, 16);
    let r = (num >> 16) + Math.round(255 * percent);
    let g = ((num >> 8) & 0x00FF) + Math.round(255 * percent);
    let b = (num & 0x0000FF) + Math.round(255 * percent);
    r = Math.max(0, Math.min(255, r));
    g = Math.max(0, Math.min(255, g));
    b = Math.max(0, Math.min(255, b));
    return '#' + (0x1000000 + r * 0x10000 + g * 0x100 + b).toString(16).slice(1);
}

function hairPath(cfg) {
    const { hairStyle, hairColor } = cfg;
    if (hairStyle === 'careca') return '';
    if (hairStyle === 'curto') {
        return `<path d="M48,88 A52,52 0 0 1 152,88 L152,58 A52,42 0 0 0 48,58 Z" fill="${hairColor}"/>`;
    }
    if (hairStyle === 'espetado') {
        return `<path d="M48,88 A52,52 0 0 1 152,88 L152,66 A52,44 0 0 0 48,66 Z
            M55,70 L64,32 L74,70
            M84,70 L96,26 L106,70
            M114,70 L126,32 L136,70" fill="${hairColor}"/>`;
    }
    if (hairStyle === 'moicano') {
        return `<path d="M88,20 L112,20 L118,88 L82,88 Z" fill="${hairColor}"/>`;
    }
    if (hairStyle === 'longo') {
        return `<path d="M48,88 A52,52 0 0 1 152,88 L152,58 A52,42 0 0 0 48,58 Z" fill="${hairColor}"/>
            <rect x="38" y="70" width="15" height="75" rx="7" fill="${hairColor}"/>
            <rect x="147" y="70" width="15" height="75" rx="7" fill="${hairColor}"/>`;
    }
    return '';
}

function outfitPath(cfg) {
    const { outfitStyle, outfitColor, skinColor } = cfg;
    const dark = shadeColor(outfitColor, -0.25);
    const light = shadeColor(outfitColor, 0.15);
    const base = `<path d="M60,150 L140,150 L162,240 L38,240 Z" fill="${outfitColor}"/>
        <ellipse cx="100" cy="150" rx="17" ry="9" fill="${skinColor}"/>`;
    if (outfitStyle === 'camiseta') {
        return base + `<path d="M83,153 Q100,163 117,153" stroke="${dark}" stroke-width="3" fill="none"/>`;
    }
    if (outfitStyle === 'jaqueta') {
        return base + `
            <path d="M85,151 L68,180 L78,240" stroke="${dark}" stroke-width="5" fill="none"/>
            <path d="M115,151 L132,180 L122,240" stroke="${dark}" stroke-width="5" fill="none"/>
            <line x1="100" y1="158" x2="100" y2="238" stroke="${dark}" stroke-width="3"/>`;
    }
    if (outfitStyle === 'moletom') {
        return base + `<path d="M74,150 Q100,133 126,150 L124,168 Q100,156 76,168 Z" fill="${light}"/>`;
    }
    if (outfitStyle === 'armadura') {
        return base + `
            <rect x="68" y="166" width="64" height="14" rx="4" fill="#cbd5e1"/>
            <rect x="72" y="192" width="56" height="14" rx="4" fill="#cbd5e1"/>
            <rect x="76" y="218" width="48" height="14" rx="4" fill="#cbd5e1"/>`;
    }
    return base;
}

function accessoryMarkup(cfg) {
    const acc = ACCESSORIES.find(a => a.id === cfg.accessory);
    if (!acc || !acc.emoji) return '';
    return `<text x="${acc.x}" y="${acc.y}" font-size="${acc.size}" text-anchor="middle">${acc.emoji}</text>`;
}

function buildAvatarSVG(cfg) {
    const { skinColor } = cfg;
    return `<svg viewBox="0 0 200 240" xmlns="http://www.w3.org/2000/svg">
        ${outfitPath(cfg)}
        <circle cx="100" cy="95" r="52" fill="${skinColor}" stroke="rgba(0,0,0,0.15)" stroke-width="2"/>
        <ellipse cx="80" cy="97" rx="6" ry="8" fill="#222"/>
        <ellipse cx="120" cy="97" rx="6" ry="8" fill="#222"/>
        <path d="M80,116 Q100,130 120,116" stroke="#222" stroke-width="4" fill="none" stroke-linecap="round"/>
        ${hairPath(cfg)}
        ${accessoryMarkup(cfg)}
    </svg>`;
}

function defaultAvatarConfig(seed) {
    return {
        skinColor: SKIN_TONES[seed % SKIN_TONES.length],
        hairStyle: HAIR_STYLES[(seed + 1) % HAIR_STYLES.length].id,
        hairColor: HAIR_COLORS[(seed + 2) % HAIR_COLORS.length],
        outfitStyle: OUTFIT_STYLES[(seed + 1) % OUTFIT_STYLES.length].id,
        outfitColor: OUTFIT_COLORS[seed % OUTFIT_COLORS.length],
        accessory: 'nenhum',
    };
}

/* ===================== ESTADO GLOBAL (em memória) ===================== */
let state = {
    currentUserId: null,
    classes: [
        { id: 'c1', name: '6º Ano A' },
        { id: 'c2', name: '7º Ano B' },
    ],
    users: [
        { id: 'u1', name: 'Direção Central', username: 'valdirjr22', password: '09222829', role: 'escola', classId: null, avatarConfig: { ...defaultAvatarConfig(5), accessory: 'coroa' }, gems: 0, trophies: 0, permissions: { view: true, edit: true, participate: false } },
        { id: 'u2', name: 'Prof. Marcos', username: 'prof.marcos', password: 'prof123', role: 'professor', classId: 'c1', avatarConfig: { ...defaultAvatarConfig(2), accessory: 'oculos' }, gems: 0, trophies: 0, permissions: { view: true, edit: true, participate: false } },
        { id: 'u3', name: 'Arthur (Guerreiro Estelar)', username: 'arthur', password: 'aluno123', role: 'aluno', classId: 'c1', avatarConfig: defaultAvatarConfig(1), gems: 60, trophies: 1420, permissions: { view: true, edit: false, participate: true } },
        { id: 'u4', name: 'Beatriz (Mestra do Foco)', username: 'beatriz', password: 'aluno123', role: 'aluno', classId: 'c1', avatarConfig: defaultAvatarConfig(3), gems: 40, trophies: 1350, permissions: { view: true, edit: false, participate: true } },
        { id: 'u5', name: 'Você (Aluno Brawler)', username: 'aluno', password: 'aluno123', role: 'aluno', classId: 'c1', avatarConfig: defaultAvatarConfig(0), gems: 320, trophies: 450, permissions: { view: true, edit: false, participate: true } },
    ],
    missions: [
        { id: 'm1', classId: 'c1', title: 'Lição de Casa em Dia', desc: 'Entregar a atividade de Matemática dentro do prazo.', rewardGems: 40, rewardXp: 50, rewardTrophies: 15 },
        { id: 'm2', classId: 'c1', title: 'Pontualidade Extrema', desc: 'Chegar na sala de aula antes do sinal tocar durante a semana.', rewardGems: 80, rewardXp: 100, rewardTrophies: 25 },
    ],
    completed: {},
    podiumPrizes: [
        { id: 'p1', type: 'ouro', desc: 'Fone de Ouvido Bluetooth (Para o 1º Lugar da Turma no Fim do Trimestre)' },
        { id: 'p2', type: 'prata', desc: 'Mochila Personalizada (Para o 2º Lugar)' },
        { id: 'p3', type: 'bronze', desc: 'Kit de Material Criativo (Para o 3º Lugar)' },
    ],
    shopItems: [
        { id: 's1', name: 'Vale Pão de Queijo + Suco', cost: 150 },
        { id: 's2', name: 'Vale Sorvete na Cantina', cost: 200 },
    ],
    activeTab: 'missions',
    activeAdminSubtab: 'admin-overview',
    selectedRankingClass: 'c1',
    selectedMissionClass: 'c1',
    avatarDraft: null,
};

let nextId = 100;
function genId(prefix) { return prefix + (nextId++); }
function getCurrentUser() { return state.users.find(u => u.id === state.currentUserId); }
function getClass(id) { return state.classes.find(c => c.id === id); }
function miniAvatar(cfg) { return buildAvatarSVG(cfg); }

/* ===================== LOGIN (usuário e senha) ===================== */
function renderLogin() {
    // Lista somente informativa (contas de demonstração) — não é clicável, o acesso real é pelo formulário de usuário/senha.
    const wrap = document.getElementById('loginUserList');
    wrap.innerHTML = '';
    state.users.forEach(u => {
        const cls = u.classId ? getClass(u.classId)?.name : 'Todas as turmas';
        const roleLabel = u.role === 'escola' ? 'Escola/Admin' : u.role === 'professor' ? 'Professor' : 'Aluno';
        const div = document.createElement('div');
        div.className = 'login-user-item';
        div.style.cursor = 'default';
        div.innerHTML = `
            <div class="mini-avatar">${miniAvatar(u.avatarConfig)}</div>
            <div>
                <div class="name">${u.name}</div>
                <div class="meta">${roleLabel} • ${cls} • usuário: <strong>${u.username}</strong> • senha: <strong>${u.password}</strong></div>
            </div>`;
        wrap.appendChild(div);
    });
    document.getElementById('loginUsername').value = '';
    document.getElementById('loginPassword').value = '';
    document.getElementById('loginError').style.display = 'none';
}

function attemptLogin() {
    const username = document.getElementById('loginUsername').value.trim();
    const password = document.getElementById('loginPassword').value;
    const errorEl = document.getElementById('loginError');
    const user = state.users.find(u => u.username.toLowerCase() === username.toLowerCase());
    if (!username || !password) {
        errorEl.innerText = '⚠️ Preencha usuário e senha.';
        errorEl.style.display = 'block';
        return;
    }
    if (!user || user.password !== password) {
        errorEl.innerText = '❌ Usuário ou senha inválidos.';
        errorEl.style.display = 'block';
        return;
    }
    errorEl.style.display = 'none';
    login(user.id);
}

function login(userId) {
    state.currentUserId = userId;
    const user = getCurrentUser();
    if (user.classId) { state.selectedRankingClass = user.classId; state.selectedMissionClass = user.classId; }
    state.activeTab = 'missions';
    document.getElementById('loginScreen').style.display = 'none';
    document.getElementById('app').style.display = 'block';
    renderAll();
}

function logout() {
    state.currentUserId = null;
    document.getElementById('app').style.display = 'none';
    document.getElementById('loginScreen').style.display = 'block';
    renderLogin();
}

function showNotification(msg) {
    const notif = document.getElementById('notification');
    notif.innerText = msg;
    notif.style.display = 'block';
    clearTimeout(window.__notifTimer);
    window.__notifTimer = setTimeout(() => { notif.style.display = 'none'; }, 3000);
}

/* ===================== TABS ===================== */
function renderTabs() {
    const user = getCurrentUser();
    const tabsBar = document.getElementById('tabsBar');
    const tabs = [
        { id: 'missions', label: '🎯 Missões', show: true },
        { id: 'shop', label: '🏪 Loja e Prêmios', show: true },
        { id: 'ranking', label: '📊 Ranking da Turma', show: true },
        { id: 'avatar', label: '🎨 Criar Avatar', show: true },
        { id: 'admin', label: '⚙️ Painel Admin', show: user.role === 'escola', adminStyle: true },
    ];
    tabsBar.innerHTML = '';
    tabs.filter(t => t.show).forEach(t => {
        const btn = document.createElement('button');
        btn.className = 'tab-btn' + (t.adminStyle ? ' admin-tab' : '') + (state.activeTab === t.id ? ' active' : '');
        btn.innerText = t.label;
        btn.onclick = () => switchTab(t.id);
        tabsBar.appendChild(btn);
    });
}

function switchTab(tabId) {
    state.activeTab = tabId;
    document.querySelectorAll('.section-content').forEach(el => el.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    renderTabs();
    renderTabContent(tabId);
}

/* ===================== HEADER ===================== */
function renderHeader() {
    const user = getCurrentUser();
    document.getElementById('headerAvatarBadge').innerHTML = miniAvatar(user.avatarConfig);
    document.getElementById('headerUserName').innerText = user.name;
    const roleLabel = user.role === 'escola' ? 'Escola/Admin' : user.role === 'professor' ? 'Professor' : 'Aluno';
    const roleBadge = document.getElementById('headerRoleBadge');
    roleBadge.innerText = roleLabel;
    roleBadge.className = 'role-badge role-' + user.role;
    document.getElementById('trophies').innerText = user.trophies;
    document.getElementById('gems').innerText = user.gems;
    const showStats = user.role === 'aluno';
    document.getElementById('trophyBadgeWrap').style.display = showStats ? 'inline-block' : 'none';
    document.getElementById('gemBadgeWrap').style.display = showStats ? 'inline-block' : 'none';
}

/* ===================== MISSÕES ===================== */
function classOptionsForUser(user) {
    if (user.role === 'escola') return state.classes;
    if (user.role === 'professor' || user.role === 'aluno') return state.classes.filter(c => c.id === user.classId);
    return [];
}

function renderMissionsClassSelector() {
    const user = getCurrentUser();
    const wrap = document.getElementById('missionsClassSelectorWrap');
    const options = classOptionsForUser(user);
    if (user.role === 'escola' && options.length > 1) {
        wrap.innerHTML = `<select class="class-selector" id="missionsClassSelect" onchange="onMissionsClassChange()"></select>`;
        const sel = document.getElementById('missionsClassSelect');
        options.forEach(c => {
            const opt = document.createElement('option');
            opt.value = c.id; opt.innerText = c.name;
            if (c.id === state.selectedMissionClass) opt.selected = true;
            sel.appendChild(opt);
        });
    } else {
        wrap.innerHTML = `<span class="stat-badge">Turma: ${getClass(state.selectedMissionClass)?.name || '—'}</span>`;
    }
}

function onMissionsClassChange() { state.selectedMissionClass = document.getElementById('missionsClassSelect').value; renderMissionsTab(); }

function renderMissionCreateForm() {
    const user = getCurrentUser();
    const wrap = document.getElementById('missionCreateFormWrap');
    const canCreate = user.permissions.edit && (user.role === 'escola' || user.role === 'professor');
    if (!canCreate) { wrap.innerHTML = ''; return; }
    const classOptions = classOptionsForUser(user);
    wrap.innerHTML = `
        <div class="game-card" style="margin-bottom:20px;">
            <h3>Criar Nova Missão</h3>
            <div class="form-group">
                <label>Turma Alvo:</label>
                <select id="newMissionClass">
                    ${classOptions.map(c => `<option value="${c.id}" ${c.id === state.selectedMissionClass ? 'selected' : ''}>${c.name}</option>`).join('')}
                </select>
            </div>
            <div class="form-group"><label>Título da Missão:</label><input type="text" id="newMissionTitle" placeholder="Ex: Redação Semanal"></div>
            <div class="form-group"><label>Descrição:</label><input type="text" id="newMissionDesc" placeholder="Ex: Entregar a redação sobre meio ambiente"></div>
            <div class="form-group"><label>Recompensa em Gemas:</label><input type="number" id="newMissionGems" value="50"></div>
            <div class="form-group"><label>Troféus ao concluir:</label><input type="number" id="newMissionTrophies" value="15"></div>
            <button class="btn-action" onclick="createMission()">Adicionar Missão</button>
        </div>`;
}

function createMission() {
    const classId = document.getElementById('newMissionClass').value;
    const title = document.getElementById('newMissionTitle').value.trim();
    const desc = document.getElementById('newMissionDesc').value.trim() || 'Missão criada pelo professor/administrador.';
    const gems = parseInt(document.getElementById('newMissionGems').value) || 0;
    const trophies = parseInt(document.getElementById('newMissionTrophies').value) || 0;
    if (!title) { showNotification('⚠️ Preencha o título da missão!'); return; }
    state.missions.push({ id: genId('m'), classId, title, desc, rewardGems: gems, rewardXp: 50, rewardTrophies: trophies });
    document.getElementById('newMissionTitle').value = '';
    document.getElementById('newMissionDesc').value = '';
    showNotification(`✅ Missão "${title}" adicionada para ${getClass(classId).name}!`);
    renderMissionsTab();
}

function renderMissionsList() {
    const user = getCurrentUser();
    const container = document.getElementById('missionsContainer');
    const classId = state.selectedMissionClass;
    const missions = state.missions.filter(m => m.classId === classId);
    container.innerHTML = '';
    if (missions.length === 0) { container.innerHTML = '<div class="empty-state">Nenhuma missão cadastrada para esta turma ainda.</div>'; return; }
    const completedByUser = state.completed[user.id] || [];
    missions.forEach(m => {
        const done = completedByUser.includes(m.id);
        const card = document.createElement('div');
        card.className = 'game-card' + (done ? ' locked' : '');
        const canComplete = user.role === 'aluno' && user.permissions.participate && user.classId === classId;
        card.innerHTML = `
            <h3>${m.title}</h3>
            <p>${m.desc}</p>
            <p><strong>Recompensa:</strong> +${m.rewardTrophies} 🏆 | 💎 ${m.rewardGems} Gemas</p>
            ${canComplete ? `<button class="btn-action" ${done ? 'disabled' : ''} onclick="completeMission('${m.id}')">${done ? 'Concluída ✔️' : 'Completar Missão'}</button>` : ''}
            ${user.role !== 'aluno' ? `<button class="btn-danger" style="margin-top:8px;" onclick="deleteMission('${m.id}')">Remover</button>` : ''}
        `;
        container.appendChild(card);
    });
}

function deleteMission(missionId) {
    const user = getCurrentUser();
    if (!(user.permissions.edit && (user.role === 'escola' || user.role === 'professor'))) return;
    state.missions = state.missions.filter(m => m.id !== missionId);
    renderMissionsTab();
    if (document.getElementById('admin-missions').classList.contains('active')) renderAdminMissionsTable();
    showNotification('🗑️ Missão removida.');
}

function completeMission(missionId) {
    const user = getCurrentUser();
    if (!user.permissions.participate) { showNotification('⚠️ Você não tem permissão para participar de missões.'); return; }
    const mission = state.missions.find(m => m.id === missionId);
    if (!mission) return;
    if (!state.completed[user.id]) state.completed[user.id] = [];
    if (state.completed[user.id].includes(missionId)) return;
    state.completed[user.id].push(missionId);
    user.gems += mission.rewardGems;
    user.trophies += mission.rewardTrophies;
    showNotification(`🎉 Missão "${mission.title}" concluída! +${mission.rewardGems} 💎 / +${mission.rewardTrophies} 🏆`);
    renderHeader();
    renderMissionsTab();
}

function renderMissionsTab() { renderMissionsClassSelector(); renderMissionCreateForm(); renderMissionsList(); }

/* ===================== LOJA (visualização) ===================== */
function renderPodiumList(containerId, showRemove) {
    const container = document.getElementById(containerId);
    container.innerHTML = '';
    if (state.podiumPrizes.length === 0) { container.innerHTML = '<div class="empty-state">Nenhum prêmio de pódio configurado ainda.</div>'; return; }
    const labels = { ouro: '🥇 Ouro', prata: '🥈 Prata', bronze: '🥉 Bronze' };
    const borders = { ouro: 'var(--gold)', prata: 'var(--silver)', bronze: 'var(--bronze)' };
    state.podiumPrizes.forEach(p => {
        const card = document.createElement('div');
        card.className = 'game-card';
        card.style.border = `2px solid ${borders[p.type]}`;
        card.innerHTML = `
            <span class="podium-tag tag-${p.type}">${labels[p.type]}</span>
            <h3 style="margin-top:10px;">${p.desc}</h3>
            <p><strong>Status:</strong> Ativo para os melhores colocados da turma</p>
            ${showRemove ? `<button class="btn-danger" onclick="removePodiumPrize('${p.id}')">Remover</button>` : ''}
        `;
        container.appendChild(card);
    });
}

function renderShopList(containerId, mode) {
    const user = getCurrentUser();
    const container = document.getElementById(containerId);
    container.innerHTML = '';
    if (state.shopItems.length === 0) { container.innerHTML = '<div class="empty-state">Nenhum item cadastrado ainda.</div>'; return; }
    state.shopItems.forEach(item => {
        const card = document.createElement('div');
        card.className = 'game-card';
        let actionHtml = '';
        if (mode === 'buy' && user.role === 'aluno') actionHtml = `<button class="btn-buy" onclick="buyItem('${item.id}')">Resgatar</button>`;
        if (mode === 'manage') actionHtml = `<button class="btn-danger" onclick="removeShopItem('${item.id}')">Remover</button>`;
        card.innerHTML = `<h3>${item.name}</h3><p><strong>Preço:</strong> 💎 ${item.cost} Gemas</p>${actionHtml}`;
        container.appendChild(card);
    });
}

function buyItem(itemId) {
    const user = getCurrentUser();
    const item = state.shopItems.find(i => i.id === itemId);
    if (!item) return;
    if (user.gems >= item.cost) {
        user.gems -= item.cost;
        renderHeader();
        showNotification(`🎉 Parabéns! Você resgatou: ${item.name}`);
        renderShopTab();
    } else {
        showNotification('❌ Gemas insuficientes! Complete mais missões.');
    }
}

function renderShopTab() { renderPodiumList('podiumContainer', false); renderShopList('shopContainer', 'buy'); }

/* ===================== RANKING ===================== */
function renderRankingClassSelector() {
    const user = getCurrentUser();
    const wrap = document.getElementById('rankingClassSelectorWrap');
    const options = classOptionsForUser(user);
    if (user.role === 'escola' && options.length > 1) {
        wrap.innerHTML = `<select class="class-selector" id="rankingClassSelect" onchange="onRankingClassChange()"></select>`;
        const sel = document.getElementById('rankingClassSelect');
        options.forEach(c => {
            const opt = document.createElement('option');
            opt.value = c.id; opt.innerText = c.name;
            if (c.id === state.selectedRankingClass) opt.selected = true;
            sel.appendChild(opt);
        });
    } else {
        wrap.innerHTML = `<span class="stat-badge">Turma: ${getClass(state.selectedRankingClass)?.name || '—'}</span>`;
    }
}

function onRankingClassChange() { state.selectedRankingClass = document.getElementById('rankingClassSelect').value; renderRankingTab(); }

function renderRankingTable() {
    const user = getCurrentUser();
    const classId = state.selectedRankingClass;
    const students = state.users.filter(u => u.role === 'aluno' && u.classId === classId).sort((a, b) => b.trophies - a.trophies);
    const table = document.getElementById('rankingTable');
    const medals = ['🥇', '🥈', '🥉'];
    const prizeLabel = { 0: 'ouro', 1: 'prata', 2: 'bronze' };
    let rows = `<tr><th>Posição</th><th>Brawler</th><th>Troféus</th><th>Prêmio de Pódio</th></tr>`;
    if (students.length === 0) { table.innerHTML = rows + `<tr><td colspan="4" class="empty-state">Nenhum aluno cadastrado nesta turma.</td></tr>`; return; }
    students.forEach((s, i) => {
        const isYou = s.id === user.id;
        const medal = i < 3 ? medals[i] : `${i + 1}º`;
        const prizeType = i < 3 ? prizeLabel[i] : null;
        const prize = prizeType ? state.podiumPrizes.find(p => p.type === prizeType) : null;
        rows += `<tr class="${isYou ? 'you-row' : ''}">
            <td>${medal}</td>
            <td><span class="mini-avatar">${miniAvatar(s.avatarConfig)}</span>${s.name}${isYou ? ' (Você)' : ''}</td>
            <td>${s.trophies.toLocaleString('pt-BR')} 🏆</td>
            <td>${prize ? `<span class="podium-tag tag-${prize.type}">${prize.desc}</span>` : '—'}</td>
        </tr>`;
    });
    table.innerHTML = rows;
}

function renderRankingTab() { renderRankingClassSelector(); renderRankingTable(); }

/* ===================== AVATAR BUILDER ===================== */
function renderAvatarStage() {
    const cfg = state.avatarDraft;
    document.getElementById('avatarStage').innerHTML = buildAvatarSVG(cfg);
    document.getElementById('avatarNameBanner').innerText = document.getElementById('brawlerNameInput').value || getCurrentUser().name;
    const user = getCurrentUser();
    const roleLabel = user.role === 'escola' ? 'Escola/Admin' : user.role === 'professor' ? 'Professor' : 'Aluno';
    const clsName = user.classId ? getClass(user.classId)?.name : 'Todas as turmas';
    const statRow = document.getElementById('avatarStatRow');
    let chips = `<div class="avatar-stat-chip">${roleLabel}</div><div class="avatar-stat-chip">🏫 ${clsName}</div>`;
    if (user.role === 'aluno') chips += `<div class="avatar-stat-chip">🏆 ${user.trophies}</div><div class="avatar-stat-chip">💎 ${user.gems}</div>`;
    statRow.innerHTML = chips;
}

function renderOptionButtons(containerId, options, selectedId, onSelect) {
    const wrap = document.getElementById(containerId);
    wrap.innerHTML = '';
    options.forEach(opt => {
        const btn = document.createElement('button');
        btn.className = 'style-btn' + (opt.id === selectedId ? ' selected' : '');
        btn.innerText = opt.label;
        btn.onclick = () => onSelect(opt.id);
        wrap.appendChild(btn);
    });
}

function renderSwatches(containerId, colors, selectedColor, onSelect) {
    const wrap = document.getElementById(containerId);
    wrap.innerHTML = '';
    colors.forEach(color => {
        const div = document.createElement('div');
        div.className = 'swatch' + (color.toLowerCase() === selectedColor.toLowerCase() ? ' selected' : '');
        div.style.background = color;
        div.onclick = () => onSelect(color);
        wrap.appendChild(div);
    });
}

function renderAvatarTab() {
    const user = getCurrentUser();
    if (!state.avatarDraft) state.avatarDraft = { ...user.avatarConfig };
    document.getElementById('brawlerNameInput').value = user.name;
    document.getElementById('brawlerNameInput').oninput = renderAvatarStage;

    renderSwatches('skinSwatches', SKIN_TONES, state.avatarDraft.skinColor, (c) => { state.avatarDraft.skinColor = c; renderAvatarTab(); });
    renderOptionButtons('hairStyleButtons', HAIR_STYLES, state.avatarDraft.hairStyle, (id) => { state.avatarDraft.hairStyle = id; renderAvatarTab(); });
    renderOptionButtons('outfitStyleButtons', OUTFIT_STYLES, state.avatarDraft.outfitStyle, (id) => { state.avatarDraft.outfitStyle = id; renderAvatarTab(); });
    renderOptionButtons('accessoryButtons', ACCESSORIES, state.avatarDraft.accessory, (id) => { state.avatarDraft.accessory = id; renderAvatarTab(); });

    document.getElementById('hairColorPicker').value = state.avatarDraft.hairColor;
    document.getElementById('outfitColorPicker').value = state.avatarDraft.outfitColor;

    renderAvatarStage();
}

function onHairColorChange() { state.avatarDraft.hairColor = document.getElementById('hairColorPicker').value; renderAvatarStage(); }
function onOutfitColorChange() { state.avatarDraft.outfitColor = document.getElementById('outfitColorPicker').value; renderAvatarStage(); }

function saveAvatar() {
    const user = getCurrentUser();
    const name = document.getElementById('brawlerNameInput').value.trim() || user.name;
    user.name = name;
    user.avatarConfig = { ...state.avatarDraft };
    renderHeader();
    showNotification(`✅ Avatar de ${name} atualizado com sucesso!`);
    renderRankingTab();
}

/* ===================== PAINEL ADMIN ===================== */
const ADMIN_SUBTABS = [
    { id: 'admin-overview', label: '📈 Visão Geral' },
    { id: 'admin-classes', label: '🏫 Turmas' },
    { id: 'admin-users', label: '👥 Usuários' },
    { id: 'admin-missions', label: '🎯 Missões (todas)' },
    { id: 'admin-shop', label: '🏪 Prêmios & Loja' },
];

function renderAdminSubtabs() {
    const wrap = document.getElementById('adminSubtabs');
    wrap.innerHTML = '';
    ADMIN_SUBTABS.forEach(t => {
        const btn = document.createElement('button');
        btn.className = 'subtab-btn' + (state.activeAdminSubtab === t.id ? ' active' : '');
        btn.innerText = t.label;
        btn.onclick = () => switchAdminSubtab(t.id);
        wrap.appendChild(btn);
    });
}

function switchAdminSubtab(id) {
    state.activeAdminSubtab = id;
    document.querySelectorAll('.subsection').forEach(el => el.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    renderAdminSubtabs();
    renderAdminSubtabContent(id);
}

function renderAdminSubtabContent(id) {
    if (id === 'admin-overview') renderAdminOverview();
    else if (id === 'admin-classes') renderAdminClassesTable();
    else if (id === 'admin-users') { populateAdminClassSelect(); toggleAdminUserClassField(); renderAdminUsersTable(); }
    else if (id === 'admin-missions') renderAdminMissionsTable();
    else if (id === 'admin-shop') { renderPodiumList('adminPodiumContainer', true); renderShopList('adminShopItemsContainer', 'manage'); }
}

function renderAdminOverview() {
    const totalGems = state.users.reduce((sum, u) => sum + (u.gems || 0), 0);
    const totalTrophies = state.users.reduce((sum, u) => sum + (u.trophies || 0), 0);
    const stats = [
        { num: state.classes.length, lbl: 'Turmas' },
        { num: state.users.filter(u => u.role === 'aluno').length, lbl: 'Alunos' },
        { num: state.users.filter(u => u.role === 'professor').length, lbl: 'Professores' },
        { num: state.missions.length, lbl: 'Missões Ativas' },
        { num: state.podiumPrizes.length, lbl: 'Prêmios de Pódio' },
        { num: state.shopItems.length, lbl: 'Itens na Loja' },
        { num: totalTrophies.toLocaleString('pt-BR'), lbl: 'Troféus Distribuídos' },
        { num: totalGems.toLocaleString('pt-BR'), lbl: 'Gemas em Circulação' },
    ];
    const grid = document.getElementById('adminOverviewGrid');
    grid.innerHTML = stats.map(s => `<div class="stat-overview-card"><div class="num">${s.num}</div><div class="lbl">${s.lbl}</div></div>`).join('');
}

function renderAdminClassesTable() {
    const table = document.getElementById('adminClassesTable');
    let rows = `<tr><th>Turma</th><th>Alunos</th><th>Professores</th><th>Missões</th><th></th></tr>`;
    state.classes.forEach(c => {
        const alunos = state.users.filter(u => u.classId === c.id && u.role === 'aluno').length;
        const profs = state.users.filter(u => u.classId === c.id && u.role === 'professor').length;
        const missoes = state.missions.filter(m => m.classId === c.id).length;
        rows += `<tr><td>${c.name}</td><td>${alunos}</td><td>${profs}</td><td>${missoes}</td>
            <td><button class="btn-danger" onclick="removeClass('${c.id}')">Remover</button></td></tr>`;
    });
    table.innerHTML = rows;
}

function removeClass(classId) {
    if (state.users.some(u => u.classId === classId)) { showNotification('⚠️ Remova ou realoque os usuários desta turma antes de excluí-la.'); return; }
    state.classes = state.classes.filter(c => c.id !== classId);
    state.missions = state.missions.filter(m => m.classId !== classId);
    renderAdminClassesTable();
    showNotification('🗑️ Turma removida.');
}

function toggleAdminUserClassField() {
    const type = document.getElementById('adminUserType').value;
    document.getElementById('adminUserClassFieldWrap').style.display = type === 'escola' ? 'none' : 'block';
}

function populateAdminClassSelect() {
    const sel = document.getElementById('adminUserClass');
    sel.innerHTML = state.classes.map(c => `<option value="${c.id}">${c.name}</option>`).join('');
}

function adminAddClass() {
    const name = document.getElementById('adminNewClassName').value.trim();
    if (!name) { showNotification('⚠️ Digite o nome da turma!'); return; }
    state.classes.push({ id: genId('c'), name });
    document.getElementById('adminNewClassName').value = '';
    showNotification(`🏫 Turma "${name}" criada!`);
    renderAdminClassesTable();
}

function adminAddUser() {
    const name = document.getElementById('adminUserName').value.trim();
    const username = document.getElementById('adminUserUsername').value.trim();
    const password = document.getElementById('adminUserPassword').value;
    const role = document.getElementById('adminUserType').value;
    const classId = role === 'escola' ? null : document.getElementById('adminUserClass').value;
    if (!name || !username || !password) { showNotification('⚠️ Preencha nome, usuário e senha!'); return; }
    if (state.users.some(u => u.username.toLowerCase() === username.toLowerCase())) { showNotification('⚠️ Esse nome de usuário já existe. Escolha outro.'); return; }
    const newUser = {
        id: genId('u'), name, username, password, role, classId,
        avatarConfig: defaultAvatarConfig(state.users.length),
        gems: 0, trophies: 0,
        permissions: {
            view: document.getElementById('permView').checked,
            edit: document.getElementById('permEdit').checked,
            participate: document.getElementById('permParticipate').checked,
        }
    };
    state.users.push(newUser);
    document.getElementById('adminUserName').value = '';
    document.getElementById('adminUserUsername').value = '';
    document.getElementById('adminUserPassword').value = '';
    showNotification(`✅ Usuário "${name}" (${role}) criado com sucesso!`);
    renderAdminUsersTable();
    renderLogin();
}

function adminResetPassword(userId) {
    const u = state.users.find(x => x.id === userId);
    if (!u) return;
    const newPass = prompt(`Nova senha para ${u.name} (usuário: ${u.username}):`, '');
    if (newPass === null) return;
    if (!newPass.trim()) { showNotification('⚠️ A senha não pode ficar vazia.'); return; }
    u.password = newPass.trim();
    showNotification(`🔑 Senha de ${u.name} atualizada.`);
    renderAdminUsersTable();
    renderLogin();
}

function renderAdminUsersTable() {
    const table = document.getElementById('adminUsersTable');
    let rows = `<tr><th>Usuário</th><th>Login</th><th>Papel</th><th>Turma</th><th>Ver</th><th>Editar</th><th>Participar</th><th></th></tr>`;
    state.users.forEach(u => {
        const roleLabel = u.role === 'escola' ? 'Escola/Admin' : u.role === 'professor' ? 'Professor' : 'Aluno';
        const cls = u.classId ? (getClass(u.classId)?.name || '—') : 'Todas';
        rows += `<tr>
            <td><span class="mini-avatar">${miniAvatar(u.avatarConfig)}</span>${u.name}</td>
            <td>${u.username}</td>
            <td>${roleLabel}</td>
            <td>${cls}</td>
            <td><input type="checkbox" ${u.permissions.view ? 'checked' : ''} onchange="togglePermission('${u.id}','view',this.checked)"></td>
            <td><input type="checkbox" ${u.permissions.edit ? 'checked' : ''} onchange="togglePermission('${u.id}','edit',this.checked)"></td>
            <td><input type="checkbox" ${u.permissions.participate ? 'checked' : ''} onchange="togglePermission('${u.id}','participate',this.checked)"></td>
            <td style="white-space:nowrap;">
                <button class="btn-secondary" onclick="adminResetPassword('${u.id}')">🔑 Senha</button>
                ${u.id !== state.currentUserId ? `<button class="btn-danger" onclick="removeUser('${u.id}')">Remover</button>` : ''}
            </td>
        </tr>`;
    });
    table.innerHTML = rows;
}

function togglePermission(userId, permKey, value) {
    const u = state.users.find(x => x.id === userId);
    if (!u) return;
    u.permissions[permKey] = value;
    showNotification(`🔧 Permissão "${permKey}" de ${u.name} atualizada.`);
    if (userId === state.currentUserId) renderTabContent(state.activeTab);
}

function removeUser(userId) {
    state.users = state.users.filter(u => u.id !== userId);
    renderAdminUsersTable();
    renderLogin();
}

function renderAdminMissionsTable() {
    const table = document.getElementById('adminMissionsTable');
    let rows = `<tr><th>Missão</th><th>Turma</th><th>Recompensa</th><th></th></tr>`;
    if (state.missions.length === 0) { table.innerHTML = rows + `<tr><td colspan="4" class="empty-state">Nenhuma missão cadastrada.</td></tr>`; return; }
    state.missions.forEach(m => {
        rows += `<tr>
            <td><strong>${m.title}</strong><br><span style="color:#94a3b8;font-size:12px;">${m.desc}</span></td>
            <td>${getClass(m.classId)?.name || '—'}</td>
            <td>💎 ${m.rewardGems} | 🏆 ${m.rewardTrophies}</td>
            <td><button class="btn-danger" onclick="deleteMission('${m.id}')">Remover</button></td>
        </tr>`;
    });
    table.innerHTML = rows;
}

function adminAddPodiumPrize() {
    const pType = document.getElementById('adminPodiumType').value;
    const desc = document.getElementById('adminPodiumPrize').value.trim();
    if (!desc) { showNotification('⚠️ Preencha a descrição do prêmio!'); return; }
    state.podiumPrizes.unshift({ id: genId('p'), type: pType, desc });
    document.getElementById('adminPodiumPrize').value = '';
    showNotification(`🏆 Prêmio de Pódio (${pType}) atualizado!`);
    renderAdminSubtabContent('admin-shop');
}

function removePodiumPrize(id) { state.podiumPrizes = state.podiumPrizes.filter(p => p.id !== id); renderAdminSubtabContent('admin-shop'); }

function adminAddShopItem() {
    const name = document.getElementById('newShopItemName').value.trim();
    const cost = parseInt(document.getElementById('newShopItemCost').value) || 0;
    if (!name) { showNotification('⚠️ Preencha o nome do item!'); return; }
    state.shopItems.push({ id: genId('s'), name, cost });
    showNotification(`🛒 Item "${name}" adicionado à loja!`);
    renderAdminSubtabContent('admin-shop');
}

function removeShopItem(id) { state.shopItems = state.shopItems.filter(i => i.id !== id); renderAdminSubtabContent('admin-shop'); }

/* ===================== RENDER GERAL ===================== */
function renderTabContent(tabId) {
    if (tabId === 'missions') renderMissionsTab();
    else if (tabId === 'shop') renderShopTab();
    else if (tabId === 'ranking') renderRankingTab();
    else if (tabId === 'avatar') { state.avatarDraft = null; renderAvatarTab(); }
    else if (tabId === 'admin') {
        renderAdminSubtabs();
        document.querySelectorAll('.subsection').forEach(el => el.classList.remove('active'));
        document.getElementById(state.activeAdminSubtab).classList.add('active');
        renderAdminSubtabContent(state.activeAdminSubtab);
    }
}

function renderAll() {
    renderHeader();
    renderTabs();
    document.querySelectorAll('.section-content').forEach(el => el.classList.remove('active'));
    document.getElementById(state.activeTab).classList.add('active');
    renderTabContent(state.activeTab);
}

renderLogin();
</script>
</body>
</html>
