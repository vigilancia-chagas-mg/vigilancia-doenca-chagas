<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vigilância da Doença de Chagas - MG</title>
  <style>
    :root {
      --primary: #0f4c5c;
      --primary-dark: #09323d;
      --secondary: #2a9d8f;
      --accent: #e76f51;
      --warning: #e9c46a;
      --bg: #f4f7f8;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --radius: 12px;
      --shadow: 0 4px 14px rgba(15, 76, 92, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    /* Cabeçalho & Hero com Panstrongylus */
    header {
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 100%);
      color: #fff;
      padding: 1.5rem 1.25rem;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.5fr 1fr;
      gap: 1.5rem;
      align-items: center;
    }

    .badge-mg {
      display: inline-block;
      background: rgba(255, 255, 255, 0.16);
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.5px;
      margin-bottom: 0.6rem;
    }

    header h1 {
      font-size: 1.75rem;
      margin-bottom: 0.4rem;
    }

    header p {
      color: #cbd5e1;
      font-size: 0.95rem;
      margin-bottom: 1rem;
    }

    .backup-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .vector-card {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: var(--radius);
      padding: 0.75rem;
      display: flex;
      gap: 0.9rem;
      align-items: center;
      backdrop-filter: blur(6px);
    }

    .vector-img-box {
      width: 110px;
      height: 90px;
      border-radius: 8px;
      overflow: hidden;
      background: #0b2933;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 1px solid rgba(255,255,255,0.25);
    }

    .vector-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .vector-info h3 {
      font-size: 0.95rem;
      color: #fff;
      font-style: italic;
    }

    .vector-info span {
      display: block;
      font-size: 0.78rem;
      color: #e2e8f0;
      margin-top: 0.2rem;
    }

    /* Painel de Indicadores (KPIs) */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin: 1.5rem auto;
      padding: 0 1.25rem;
    }

    .kpi-card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 1.1rem 1.25rem;
      box-shadow: var(--shadow);
      border-left: 4px solid var(--primary);
    }

    .kpi-card.funed-sent { border-left-color: var(--secondary); }
    .kpi-card.funed-wait { border-left-color: #d97706; }
    .kpi-card.pits { border-left-color: #2563eb; }
    .kpi-card.monthly { border-left-color: var(--accent); }

    .kpi-title {
      font-size: 0.8rem;
      text-transform: uppercase;
      color: var(--muted);
      font-weight: 700;
    }

    .kpi-value {
      font-size: 1.8rem;
      font-weight: 800;
      color: var(--text);
      margin-top: 0.2rem;
    }

    /* Navegação por Abas */
    .nav-wrapper {
      padding: 0 1.25rem;
      margin-bottom: 1.25rem;
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      background: var(--card);
      padding: 0.5rem;
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    .tab-btn {
      border: none;
      background: transparent;
      padding: 0.65rem 1.1rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.92rem;
      color: var(--muted);
      cursor: pointer;
      transition: all 0.2s;
    }

    .tab-btn:hover {
      background: #f1f5f9;
      color: var(--primary);
    }

    .tab-btn.active {
      background: var(--primary);
      color: #fff;
    }

    /* Conteúdo Principal */
    main {
      padding: 0 1.25rem 3rem;
    }

    .tab-section {
      display: none;
    }

    .tab-section.active {
      display: block;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 1.5rem;
      box-shadow: var(--shadow);
      margin-bottom: 1.5rem;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 1.25rem;
      padding-bottom: 0.75rem;
      border-bottom: 1px solid var(--border);
    }

    .card-header h2 {
      font-size: 1.2rem;
      color: var(--primary-dark);
    }

    /* Formulários */
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 1rem;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
    }

    .form-group.full {
      grid-column: 1 / -1;
    }

    label {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--text);
    }

    input, select, textarea {
      padding: 0.6rem 0.75rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.92rem;
      color: var(--text);
      background: #fff;
    }

    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(15, 76, 92, 0.12);
    }

    /* Botões */
    .btn {
      border: none;
      padding: 0.62rem 1.15rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      transition: opacity 0.2s, transform 0.1s;
    }

    .btn:hover { opacity: 0.92; }
    .btn:active { transform: scale(0.99); }

    .btn-primary { background: var(--primary); color: #fff; }
    .btn-secondary { background: var(--secondary); color: #fff; }
    .btn-outline { background: rgba(255,255,255,0.14); color: #fff; border: 1px solid rgba(255,255,255,0.3); }
    .btn-sm { padding: 0.35rem 0.65rem; font-size: 0.8rem; }
    .btn-danger { background: #fee2e2; color: #b91c1c; }
    .btn-info { background: #e0f2fe; color: #0369a1; }

    /* Tabelas */
    .table-responsive {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    th, td {
      text-align: left;
      padding: 0.75rem 0.85rem;
      border-bottom: 1px solid var(--border);
    }

    th {
      background: #f8fafc;
      color: var(--muted);
      font-weight: 700;
      font-size: 0.8rem;
      text-transform: uppercase;
    }

    tr:hover td {
      background: #f8fafc;
    }

    /* Status Badges */
    .status {
      display: inline-block;
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .status-local { background: #e2e8f0; color: #334155; }
    .status-enviada { background: #dbeafe; color: #1d4ed8; }
    .status-aguardando { background: #fef3c7; color: #b45309; }
    .status-negativo { background: #dcfce7; color: #15803d; }
    .status-positivo { background: #fee2e2; color: #b91c1c; }
    .status-ativo { background: #dcfce7; color: #15803d; }
    .status-inativo { background: #f1f5f9; color: #64748b; }

    .filter-bar {
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .empty-state {
      text-align: center;
      padding: 2rem 1rem;
      color: var(--muted);
      font-size: 0.92rem;
    }

    @media (max-width: 768px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }
      header h1 {
        font-size: 1.4rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container hero-grid">
      <div>
        <span class="badge-mg">VIGILÂNCIA ENTOMOLÓGICA • MINAS GERAIS</span>
        <h1>Vigilância da Doença de Chagas</h1>
        <p>Controle de ocorrências de triatomíneos, rede de PITs, remessas laboratoriais à FUNED e produção mensal de campo.</p>
        <div class="backup-actions">
          <button class="btn btn-outline btn-sm" onclick="exportarDados()">⬇ Exportar Backup (JSON)</button>
          <label class="btn btn-outline btn-sm" style="cursor:pointer;">
            ⬆ Importar Backup
            <input type="file" id="importFile" accept=".json" style="display:none;" onchange="importarDados(event)" />
          </label>
        </div>
      </div>

      <!-- Card com Foto do Panstrongylus -->
      <div class="vector-card">
        <div class="vector-img-box">
          <!-- Salve a foto desejada na pasta do repositório como 'panstrongylus.jpg' -->
          <img
            src="panstrongylus.jpg"
            alt="Panstrongylus megistus"
            onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22110%22 height=%2290%22 viewBox=%220 0 110 90%22><rect width=%22110%22 height=%2290%22 fill=%22%230b2933%22/><text x=%2250%25%22 y=%2245%25%22 fill=%22%23e9c46a%22 font-family=%22sans-serif%22 font-size=%2211%22 font-weight=%22bold%22 text-anchor=%22middle%22>Panstrongylus</text><text x=%2250%25%22 y=%2265%25%22 fill=%22%2394a3b8%22 font-family=%22sans-serif%22 font-size=%229%22 text-anchor=%22middle%22>panstrongylus.jpg</text></svg>';"
          />
        </div>
        <div class="vector-info">
          <h3>Panstrongylus megistus</h3>
          <span>Principal vetor silvestre/domiciliar em MG. Antenas inseridas próximas aos olhos e corpo robusto com manchas avermelhadas.</span>
        </div>
      </div>
    </div>
  </header>

  <!-- Indicadores Gerais -->
  <section class="container kpi-grid">
    <div class="kpi-card">
      <div class="kpi-title">Ocorrências Registradas</div>
      <div class="kpi-value" id="kpiOcorrencias">0</div>
    </div>
    <div class="kpi-card funed-sent">
      <div class="kpi-title">Amostras Enviadas à FUNED</div>
      <div class="kpi-value" id="kpiFunedEnviadas">0</div>
    </div>
    <div class="kpi-card funed-wait">
      <div class="kpi-title">Aguardando Resultado FUNED</div>
      <div class="kpi-value" id="kpiFunedAguardando">0</div>
    </div>
    <div class="kpi-card pits">
      <div class="kpi-title">PITs Ativos</div>
      <div class="kpi-value" id="kpiPits">0</div>
    </div>
    <div class="kpi-card monthly">
      <div class="kpi-title">Imóveis Trabalhados (Ano)</div>
      <div class="kpi-value" id="kpiTrabalhos">0</div>
    </div>
  </section>

  <!-- Menu de Navegação -->
  <div class="container nav-wrapper">
    <nav class="tabs">
      <button class="tab-btn active" onclick="abrirAba('aba-ocorrencias', this)">1. Registrar Ocorrência</button>
      <button class="tab-btn" onclick="abrirAba('aba-funed', this)">2. Amostras & Resultados FUNED</button>
      <button class="tab-btn" onclick="abrirAba('aba-pits', this)">3. Cadastro de PITs</button>
      <button class="tab-btn" onclick="abrirAba('aba-mensal', this)">4. Trabalhos Realizados Mensais</button>
    </nav>
  </div>

  <main class="container">

    <!-- ABA 1: REGISTRAR OCORRÊNCIA (UNIFICADA) -->
    <section id="aba-ocorrencias" class="tab-section active">
      <div class="card">
        <div class="card-header">
          <h2>Registrar Ocorrência de Triatomíneo</h2>
        </div>
        <form id="formOcorrencia" onsubmit="salvarOcorrencia(event)">
          <div class="form-grid">
            <div class="form-group">
              <label for="ocData">Data da Captura/Notificação *</label>
              <input type="date" id="ocData" required />
            </div>
            <div class="form-group">
              <label for="ocLocalidade">Localidade / Comunidade / Bairro *</label>
              <input type="text" id="ocLocalidade" placeholder="Ex.: Zona Rural - Córrego Fundo" required />
            </div>
            <div class="form-group">
              <label for="ocEndereco">Endereço / Ponto de Referência *</label>
              <input type="text" id="ocEndereco" placeholder="Ex.: Fazenda Boa Vista, s/n" required />
            </div>
            <div class="form-group">
              <label for="ocMorador">Nome do Morador / Notificante</label>
              <input type="text" id="ocMorador" placeholder="Nome completo" />
            </div>
            <div class="form-group">
              <label for="ocAmbiente">Ambiente de Captura *</label>
              <select id="ocAmbiente" required>
                <option value="Intradomicílio">Intradomicílio (dentro da casa)</option>
                <option value="Peridomicílio">Peridomicílio (galinheiro, paiol, curral)</option>
              </select>
            </div>
            <div class="form-group">
              <label for="ocEspecie">Espécie Suspeita</label>
              <select id="ocEspecie">
                <option value="Panstrongylus megistus">Panstrongylus megistus</option>
                <option value="Triatoma sordida">Triatoma sordida</option>
                <option value="Triatoma infestans">Triatoma infestans</option>
                <option value="Rhodnius neglectus">Rhodnius neglectus</option>
                <option value="Outro / Não identificado">Outro / Não identificado</option>
              </select>
            </div>
            <div class="form-group">
              <label for="ocQtd">Quantidade de Exemplares *</label>
              <input type="number" id="ocQtd" min="1" value="1" required />
            </div>
            <div class="form-group">
              <label for="ocPit">PIT de Origem (opcional)</label>
              <select id="ocPit">
                <option value="">Entrega direta / Busca ativa</option>
              </select>
            </div>
            <div class="form-group">
              <label for="ocStatusFuned">Situação da Amostra (FUNED) *</label>
              <select id="ocStatusFuned" required>
                <option value="Triagem Local">Triagem Local (não enviada)</option>
                <option value="Enviada à FUNED">Enviada à FUNED</option>
                <option value="Aguardando Resultado">Aguardando Resultado da FUNED</option>
              </select>
            </div>
            <div class="form-group">
              <label for="ocProtocolo">Nº Protocolo / Ofício FUNED</label>
              <input type="text" id="ocProtocolo" placeholder="Ex.: FUNED-2026-014" />
            </div>
          </div>
          <div style="margin-top: 1.2rem;">
            <button type="submit" class="btn btn-primary">Salvar Ocorrência</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h2>Histórico de Ocorrências Registradas</h2>
        </div>
        <div class="table-responsive">
          <table>
            <thead>
              <tr>
                <th>Data</th>
                <th>Localidade / Endereço</th>
                <th>Ambiente</th>
                <th>Espécie (Qtd)</th>
                <th>Status FUNED</th>
                <th>Ações</th>
              </tr>
            </thead>
            <tbody id="tabelaOcorrencias"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ABA 2: AMOSTRAS ENVIADAS E AGUARDANDO RESULTADO FUNED -->
    <section id="aba-funed" class="tab-section">
      <div class="card">
        <div class="card-header">
          <h2>Acompanhamento Laboratorial — FUNED</h2>
          <div class="filter-bar">
            <button class="btn btn-sm btn-primary" onclick="filtrarFuned('TODOS')">Todas Remessas</button>
            <button class="btn btn-sm btn-info" onclick="filtrarFuned('Enviada à FUNED')">Enviadas à FUNED</button>
            <button class="btn btn-sm" style="background:#fef3c7;color:#b45309;" onclick="filtrarFuned('Aguardando Resultado')">Aguardando Resultado</button>
            <button class="btn btn-sm" style="background:#dcfce7;color:#15803d;" onclick="filtrarFuned('Concluído')">Resultados Recebidos</button>
          </div>
        </div>
        <p style="font-size:0.88rem; color:var(--muted); margin-bottom:1rem;">
          Gerencie aqui as amostras encaminhadas à Fundação Ezequiel Dias (FUNED), atualize para <strong>Aguardando Resultado</strong> ou registre o laudo final de exame parasitológico (<em>Trypanosoma cruzi</em>).
        </p>
        <div class="table-responsive">
          <table>
            <thead>
              <tr>
                <th>Protocolo</th>
                <th>Data</th>
                <th>Localidade / Morador</th>
                <th>Espécie (Qtd)</th>
                <th>Status Atual</th>
                <th>Laudo / Resultado</th>
                <th>Atualizar Situação</th>
              </tr>
            </thead>
            <tbody id="tabelaFuned"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ABA 3: CADASTRO DE PITS -->
    <section id="aba-pits" class="tab-section">
      <div class="card">
        <div class="card-header">
          <h2>Cadastrar Posto de Informação de Triatomíneos (PIT)</h2>
        </div>
        <form id="formPit" onsubmit="salvarPit(event)">
          <div class="form-grid">
            <div class="form-group">
              <label for="pitNome">Nome / Identificação do PIT *</label>
              <input type="text" id="pitNome" placeholder="Ex.: PIT Escola Rural São José" required />
            </div>
            <div class="form-group">
              <label for="pitLocalidade">Comunidade / Distrito *</label>
              <input type="text" id="pitLocalidade" placeholder="Ex.: Distrito de Guardinha" required />
            </div>
            <div class="form-group">
              <label for="pitResponsavel">Colaborador Responsável *</label>
              <input type="text" id="pitResponsavel" placeholder="Nome do voluntário / servidor" required />
            </div>
            <div class="form-group">
              <label for="pitTelefone">Telefone / WhatsApp</label>
              <input type="text" id="pitTelefone" placeholder="(35) 99999-9999" />
            </div>
            <div class="form-group">
              <label for="pitStatus">Situação do PIT *</label>
              <select id="pitStatus">
                <option value="Ativo">Ativo</option>
                <option value="Inativo">Inativo</option>
              </select>
            </div>
          </div>
          <div style="margin-top: 1.2rem;">
            <button type="submit" class="btn btn-primary">Cadastrar PIT</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h2>PITs Cadastrados no Município</h2>
        </div>
        <div class="table-responsive">
          <table>
            <thead>
              <tr>
                <th>PIT</th>
                <th>Comunidade / Distrito</th>
                <th>Responsável</th>
                <th>Contato</th>
                <th>Status</th>
                <th>Ações</th>
              </tr>
            </thead>
            <tbody id="tabelaPits"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ABA 4: TRABALHOS REALIZADOS MENSAIS -->
    <section id="aba-mensal" class="tab-section">
      <div class="card">
        <div class="card-header">
          <h2>Registrar Trabalhos Realizados Mensais</h2>
        </div>
        <form id="formMensal" onsubmit="salvarMensal(event)">
          <div class="form-grid">
            <div class="form-group">
              <label for="menMes">Mês / Ano de Referência *</label>
              <input type="month" id="menMes" required />
            </div>
            <div class="form-group">
              <label for="menLocalidade">Localidade / Zona Trabalhada *</label>
              <input type="text" id="menLocalidade" placeholder="Ex.: Zona Rural Setor Norte" required />
            </div>
            <div class="form-group">
              <label for="menPesquisados">Imóveis Pesquisados *</label>
              <input type="number" id="menPesquisados" min="0" value="0" required />
            </div>
            <div class="form-group">
              <label for="menPositivos">Imóveis Positivos (com foco)</label>
              <input type="number" id="menPositivos" min="0" value="0" required />
            </div>
            <div class="form-group">
              <label for="menBorrifados">Imóveis Borrifados / Tratados</label>
              <input type="number" id="menBorrifados" min="0" value="0" required />
            </div>
            <div class="form-group">
              <label for="menPalestras">Ações Educativas / Visitas PITs</label>
              <input type="number" id="menPalestras" min="0" value="0" />
            </div>
            <div class="form-group full">
              <label for="menObs">Observações / Insecticida utilizado / Equipe</label>
              <input type="text" id="menObs" placeholder="Detalhes relevantes da atividade mensal..." />
            </div>
          </div>
          <div style="margin-top: 1.2rem;">
            <button type="submit" class="btn btn-primary">Salvar Produção Mensal</button>
          </div>
        </form>
      </div>

      <div class="card">
        <div class="card-header">
          <h2>Consolidado de Trabalhos Mensais</h2>
        </div>
        <div class="table-responsive">
          <table>
            <thead>
              <tr>
                <th>Mês/Ano</th>
                <th>Localidade</th>
                <th>Pesquisados</th>
                <th>Positivos</th>
                <th>Borrifados</th>
                <th>Ações Educ./PIT</th>
                <th>Observações</th>
                <th>Ações</th>
              </tr>
            </thead>
            <tbody id="tabelaMensal"></tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <script>
    // Estado da aplicação salvo no localStorage
    const STORAGE_KEY = 'vigilancia_chagas_mg_v2';
    let filtroFunedAtual = 'TODOS';

    let db = JSON.parse(localStorage.getItem(STORAGE_KEY)) || {
      ocorrencias: [],
      pits: [],
      trabalhosMensais: []
    };

    function persistir() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
      atualizarTudo();
    }

    // Navegação entre abas
    function abrirAba(idAba, btn) {
      document.querySelectorAll('.tab-section').forEach(sec => sec.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(idAba).classList.add('active');
      btn.classList.add('active');
    }

    // --- 1. OCORRÊNCIAS ---
    function salvarOcorrencia(e) {
      e.preventDefault();
      const nova = {
        id: Date.now(),
        data: document.getElementById('ocData').value,
        localidade: document.getElementById('ocLocalidade').value.trim(),
        endereco: document.getElementById('ocEndereco').value.trim(),
        morador: document.getElementById('ocMorador').value.trim() || 'Não informado',
        ambiente: document.getElementById('ocAmbiente').value,
        especie: document.getElementById('ocEspecie').value,
        qtd: parseInt(document.getElementById('ocQtd').value, 10) || 1,
        pitId: document.getElementById('ocPit').value,
        statusFuned: document.getElementById('ocStatusFuned').value,
        protocolo: document.getElementById('ocProtocolo').value.trim() || '-',
        resultadoFuned: 'Pendente'
      };
      db.ocorrencias.unshift(nova);
      e.target.reset();
      document.getElementById('ocData').valueAsDate = new Date();
      persistir();
    }

    function enviarParaFuned(id) {
      const item = db.ocorrencias.find(o => o.id === id);
      if (!item) return;
      const proto = prompt('Informe o número de protocolo/ofício para a FUNED (opcional):', item.protocolo !== '-' ? item.protocolo : '');
      if (proto !== null) {
        item.protocolo = proto.trim() || 'S/N';
        item.statusFuned = 'Enviada à FUNED';
        persistir();
      }
    }

    function excluirOcorrencia(id) {
      if (confirm('Deseja excluir esta ocorrência?')) {
        db.ocorrencias = db.ocorrencias.filter(o => o.id !== id);
        persistir();
      }
    }

    // --- 2. FUNED ---
    function filtrarFuned(filtro) {
      filtroFunedAtual = filtro;
      renderizarFuned();
    }

    function atualizarStatusFuned(id, novoStatus) {
      const item = db.ocorrencias.find(o => o.id === id);
      if (!item) return;
      item.statusFuned = novoStatus;
      if (novoStatus === 'Concluído') {
        const res = prompt('Qual foi o resultado do exame parasitológico na FUNED?\nDigite: POSITIVO ou NEGATIVO', 'NEGATIVO');
        if (res) {
          item.resultadoFuned = res.trim().toUpperCase();
        }
      }
      persistir();
    }

    // --- 3. PITS ---
    function salvarPit(e) {
      e.preventDefault();
      const novoPit = {
        id: Date.now(),
        nome: document.getElementById('pitNome').value.trim(),
        localidade: document.getElementById('pitLocalidade').value.trim(),
        responsavel: document.getElementById('pitResponsavel').value.trim(),
        telefone: document.getElementById('pitTelefone').value.trim() || '-',
        status: document.getElementById('pitStatus').value
      };
      db.pits.unshift(novoPit);
      e.target.reset();
      persistir();
    }

    function alternarStatusPit(id) {
      const pit = db.pits.find(p => p.id === id);
      if (pit) {
        pit.status = pit.status === 'Ativo' ? 'Inativo' : 'Ativo';
        persistir();
      }
    }

    function excluirPit(id) {
      if (confirm('Excluir este PIT do cadastro?')) {
        db.pits = db.pits.filter(p => p.id !== id);
        persistir();
      }
    }

    // --- 4. TRABALHOS MENSAIS ---
    function salvarMensal(e) {
      e.preventDefault();
      const reg = {
        id: Date.now(),
        mes: document.getElementById('menMes').value,
        localidade: document.getElementById('menLocalidade').value.trim(),
        pesquisados: parseInt(document.getElementById('menPesquisados').value, 10) || 0,
        positivos: parseInt(document.getElementById('menPositivos').value, 10) || 0,
        borrifados: parseInt(document.getElementById('menBorrifados').value, 10) || 0,
        palestras: parseInt(document.getElementById('menPalestras').value, 10) || 0,
        obs: document.getElementById('menObs').value.trim() || '-'
      };
      db.trabalhosMensais.unshift(reg);
      e.target.reset();
      persistir();
    }

    function excluirMensal(id) {
      if (confirm('Excluir este registro mensal?')) {
        db.trabalhosMensais = db.trabalhosMensais.filter(m => m.id !== id);
        persistir();
      }
    }

    // --- RENDERIZAÇÃO ---
    function formatarData(iso) {
      if (!iso) return '-';
      const [y, m, d] = iso.split('-');
      return d ? `${d}/${m}/${y}` : `${m}/${y}`;
    }

    function badgeStatusFuned(status, resultado) {
      if (status === 'Triagem Local') return '<span class="status status-local">Triagem Local</span>';
      if (status === 'Enviada à FUNED') return '<span class="status status-enviada">Enviada à FUNED</span>';
      if (status === 'Aguardando Resultado') return '<span class="status status-aguardando">Aguardando Resultado</span>';
      if (status === 'Concluído') {
        const cls = resultado && resultado.includes('POSITIVO') ? 'status-positivo' : 'status-negativo';
        return `<span class="status ${cls}">Concluído (${resultado})</span>`;
      }
      return status;
    }

    function renderizarOcorrencias() {
      const tbody = document.getElementById('tabelaOcorrencias');
      if (!db.ocorrencias.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="empty-state">Nenhuma ocorrência registrada ainda.</td></tr>';
        return;
      }
      tbody.innerHTML = db.ocorrencias.map(o => `
        <tr>
          <td>${formatarData(o.data)}</td>
          <td><strong>${o.localidade}</strong><br><small style="color:var(--muted)">${o.endereco} • Morador: ${o.morador}</small></td>
          <td>${o.ambiente}</td>
          <td><em>${o.especie}</em> (${o.qtd})</td>
          <td>${badgeStatusFuned(o.statusFuned, o.resultadoFuned)}</td>
          <td>
            ${o.statusFuned === 'Triagem Local' ? `<button class="btn btn-sm btn-info" onclick="enviarParaFuned(${o.id})">Enviar FUNED</button>` : ''}
            <button class="btn btn-sm btn-danger" onclick="excluirOcorrencia(${o.id})">Excluir</button>
          </td>
        </tr>
      `).join('');
    }

    function renderizarFuned() {
      const tbody = document.getElementById('tabelaFuned');
      const remessas = db.ocorrencias.filter(o => o.statusFuned !== 'Triagem Local');
      const filtradas = filtroFunedAtual === 'TODOS'
        ? remessas
        : remessas.filter(o => o.statusFuned === filtroFunedAtual);

      if (!filtradas.length) {
        tbody.innerHTML = '<tr><td colspan="7" class="empty-state">Nenhuma amostra encontrada neste filtro.</td></tr>';
        return;
      }

      tbody.innerHTML = filtradas.map(o => `
        <tr>
          <td><strong>${o.protocolo}</strong></td>
          <td>${formatarData(o.data)}</td>
          <td>${o.localidade}<br><small style="color:var(--muted)">${o.morador}</small></td>
          <td><em>${o.especie}</em> (${o.qtd})</td>
          <td>${badgeStatusFuned(o.statusFuned, o.resultadoFuned)}</td>
          <td><strong>${o.resultadoFuned}</strong></td>
          <td style="display:flex; gap:0.35rem; flex-wrap:wrap;">
            <button class="btn btn-sm btn-info" onclick="atualizarStatusFuned(${o.id}, 'Enviada à FUNED')">Enviada</button>
            <button class="btn btn-sm" style="background:#fef3c7;color:#b45309;" onclick="atualizarStatusFuned(${o.id}, 'Aguardando Resultado')">Aguardando</button>
            <button class="btn btn-sm btn-secondary" onclick="atualizarStatusFuned(${o.id}, 'Concluído')">Lançar Laudo</button>
          </td>
        </tr>
      `).join('');
    }

    function renderizarPits() {
      const tbody = document.getElementById('tabelaPits');
      const selectPit = document.getElementById('ocPit');

      selectPit.innerHTML = '<option value="">Entrega direta / Busca ativa</option>' +
        db.pits.filter(p => p.status === 'Ativo').map(p => `<option value="${p.id}">${p.nome} (${p.localidade})</option>`).join('');

      if (!db.pits.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="empty-state">Nenhum PIT cadastrado.</td></tr>';
        return;
      }

      tbody.innerHTML = db.pits.map(p => `
        <tr>
          <td><strong>${p.nome}</strong></td>
          <td>${p.localidade}</td>
          <td>${p.responsavel}</td>
          <td>${p.telefone}</td>
          <td><span class="status ${p.status === 'Ativo' ? 'status-ativo' : 'status-inativo'}">${p.status}</span></td>
          <td>
            <button class="btn btn-sm btn-info" onclick="alternarStatusPit(${p.id})">Ativar/Inativar</button>
            <button class="btn btn-sm btn-danger" onclick="excluirPit(${p.id})">Excluir</button>
          </td>
        </tr>
      `).join('');
    }

    function renderizarMensal() {
      const tbody = document.getElementById('tabelaMensal');
      if (!db.trabalhosMensais.length) {
        tbody.innerHTML = '<tr><td colspan="8" class="empty-state">Nenhum trabalho mensal lançado.</td></tr>';
        return;
      }

      tbody.innerHTML = db.trabalhosMensais.map(m => `
        <tr>
          <td><strong>${formatarData(m.mes)}</strong></td>
          <td>${m.localidade}</td>
          <td>${m.pesquisados}</td>
          <td>${m.positivos}</td>
          <td>${m.borrifados}</td>
          <td>${m.palestras}</td>
          <td>${m.obs}</td>
          <td><button class="btn btn-sm btn-danger" onclick="excluirMensal(${m.id})">Excluir</button></td>
        </tr>
      `).join('');
    }

    function atualizarKpis() {
      document.getElementById('kpiOcorrencias').textContent = db.ocorrencias.length;
      document.getElementById('kpiFunedEnviadas').textContent = db.ocorrencias.filter(o => o.statusFuned === 'Enviada à FUNED').length;
      document.getElementById('kpiFunedAguardando').textContent = db.ocorrencias.filter(o => o.statusFuned === 'Aguardando Resultado').length;
      document.getElementById('kpiPits').textContent = db.pits.filter(p => p.status === 'Ativo').length;
      const totalImoveis = db.trabalhosMensais.reduce((acc, item) => acc + (item.pesquisados || 0), 0);
      document.getElementById('kpiTrabalhos').textContent = totalImoveis;
    }

    function atualizarTudo() {
      atualizarKpis();
      renderizarOcorrencias();
      renderizarFuned();
      renderizarPits();
      renderizarMensal();
    }

    // Exportar / Importar Backup JSON
    function exportarDados() {
      const blob = new Blob([JSON.stringify(db, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `backup-vigilancia-chagas-${new Date().toISOString().slice(0,10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
    }

    function importarDados(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        try {
          const parsed = JSON.parse(e.target.result);
          if (parsed.ocorrencias && parsed.pits && parsed.trabalhosMensais) {
            db = parsed;
            persistir();
            alert('Backup restaurado com sucesso!');
          } else {
            alert('Arquivo inválido.');
          }
        } catch {
          alert('Erro ao ler o arquivo JSON.');
        }
      };
      reader.readAsText(file);
    }

    // Inicialização
    document.getElementById('ocData').valueAsDate = new Date();
    atualizarTudo();
  </script>
</body>
</html>
