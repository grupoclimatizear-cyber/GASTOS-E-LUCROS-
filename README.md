<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Gastos & Lucros</title>

  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#111111">

  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="top">
    <div>
      <h1>Gastos & Lucros</h1>
      <p class="muted">Controle simples, offline e grátis.</p>
    </div>
    <button id="btnInstall" class="btn ghost" hidden>Instalar</button>
  </header>

  <main class="grid">
    <section class="card">
      <h2>Novo lançamento</h2>

      <div class="row">
        <label>Tipo</label>
        <select id="tipo">
          <option value="receita">Receita</option>
          <option value="despesa">Despesa</option>
        </select>
      </div>

      <div class="row">
        <label>Categoria</label>
        <select id="categoria">
          <option value="Serviço">Serviço</option>
          <option value="Venda">Venda</option>
          <option value="Material">Material</option>
          <option value="Combustível">Combustível</option>
          <option value="Alimentação">Alimentação</option>
          <option value="Ferramenta">Ferramenta</option>
          <option value="Imposto">Imposto</option>
          <option value="Outro">Outro</option>
        </select>
      </div>

      <div class="row">
        <label>Descrição</label>
        <input id="descricao" placeholder="Ex: Instalação 12k BTU / Compra de tubulação" />
      </div>

      <div class="row">
        <label>Valor (R$)</label>
        <input id="valor" inputmode="decimal" placeholder="Ex: 350,00" />
      </div>

      <div class="row">
        <label>Data</label>
        <input id="data" type="date" />
      </div>

      <div class="actions">
        <button id="salvar" class="btn">Salvar</button>
        <button id="limpar" class="btn ghost">Limpar campos</button>
      </div>

      <p class="muted small">
        Dica: “Receita” = entrou dinheiro. “Despesa” = saiu dinheiro.
      </p>
    </section>

    <section class="card">
      <div class="between">
        <h2>Resumo</h2>
        <div class="pill" id="mesAtual"></div>
      </div>

      <div class="kpis">
        <div class="kpi">
          <div class="kpiLabel">Receitas</div>
          <div class="kpiVal" id="kpiReceita">R$ 0,00</div>
        </div>
        <div class="kpi">
          <div class="kpiLabel">Despesas</div>
          <div class="kpiVal" id="kpiDespesa">R$ 0,00</div>
        </div>
        <div class="kpi">
          <div class="kpiLabel">Lucro (Receita - Despesa)</div>
          <div class="kpiVal" id="kpiLucro">R$ 0,00</div>
        </div>
        <div class="kpi">
          <div class="kpiLabel">Saldo acumulado</div>
          <div class="kpiVal" id="kpiSaldo">R$ 0,00</div>
        </div>
      </div>

      <hr />

      <h3>Filtros</h3>
      <div class="filters">
        <div class="row">
          <label>Mês</label>
          <input id="fMes" type="month" />
        </div>
        <div class="row">
          <label>Buscar</label>
          <input id="fBusca" placeholder="Ex: material, gasolina, instalação..." />
        </div>
      </div>

      <div class="actions">
        <button id="exportar" class="btn ghost">Exportar CSV</button>
        <button id="apagarTudo" class="btn danger">Apagar tudo</button>
      </div>
    </section>

    <section class="card full">
      <div class="between">
        <h2>Lançamentos</h2>
        <div class="muted small" id="contador">0 itens</div>
      </div>

      <div class="tableWrap">
        <table>
          <thead>
            <tr>
              <th>Data</th>
              <th>Tipo</th>
              <th>Categoria</th>
              <th>Descrição</th>
              <th class="right">Valor</th>
              <th></th>
            </tr>
          </thead>
          <tbody id="lista"></tbody>
        </table>
      </div>
    </section>
  </main>

  <script src="app.js"></script>
</body>
</html>
