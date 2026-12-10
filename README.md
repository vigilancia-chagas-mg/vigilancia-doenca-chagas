

Passa o código que eu acrescente no site

Vamos fazer diretamente no seu site CHAGAS INFO, aproveitando a interface que já está publicada.

Analisei a estrutura atual. Vamos acrescentar o módulo PITs, cadastro dos postos, visitas mensais, vigilância ativa e passiva, e melhorar o registro dos barbeiros.

Importante: não vamos criar outro site. Vamos substituir o código atual pelo novo, mantendo o endereço do GitHub Pages.

A nova versão terá:

Foto do Panstrongylus megistus na página inicial.

Um único botão de registro de ocorrência.

Cadastro individual de PITs.

Histórico de visitas mensais dentro de cada PIT.

Separação entre vigilância ativa e passiva.

Adultos, ninfas e resultados positivos separados.

Ambientes INTRA e PERI.

Relatórios separados por modalidade.

Arquivo preparado
Criei uma nova versão do CHAGAS INFO com o módulo de PITs e visitas mensais.

index-chagas-info.html

Arquivo HTML completo • 21 KB
Baixar o código atualizado⁠

Como colocar no GitHub
Baixe o arquivo.

Abra seu repositório vigilancia-doenca-chagas.

Entre no arquivo index.html.

Clique no lápis para editar.

Substitua o código antigo pelo conteúdo do arquivo novo.

Clique em Commit changes.

Atenção: esta versão ainda salva os dados localmente no navegador. Não apague a versão antiga sem fazer uma cópia de segurança.

Uma observação
A fotografia do Panstrongylus megistus está preparada como espaço reservado. Precisamos colocar a foto identificada na pasta assets do repositório.

Depois da atualização, vamos testar juntos o cadastro dos PITs e o histórico de visitas mensais antes de avançar para a importação dos mapas.


index-chagas-info.html
HTML
Anexo do usuário
Me passa que eu acrescento aqui
Já vi onde você está! Você está no editor do GitHub, mas atenção: essa tela parece ser do arquivo README.md, não do index.html.

Não coloque o código nessa página, pois isso pode alterar a apresentação do repositório sem atualizar o site.

Faça assim pelo celular:
Toque na seta de voltar do navegador.

Volte à página principal do repositório.

Procure o arquivo chamado index.html.

Abra esse arquivo.

Toque no lápis (Editar).

Selecione o código antigo e substitua pelo novo.

Aqui está o código completo para usar:

Baixar código atualizado do CHAGAS INFO⁠

Quando chegar na página onde aparece index.html, mande uma foto da tela. Vou te orientar exatamente onde tocar, passo a passo, para não apagar nada errado.


index-chagas-info.html
HTML
Me mande o código aqui
Claro! Segue o código completo para o CHAGAS INFO.

Atenção: crie ou abra o arquivo index.html no GitHub. Não cole no README.md.

Copie todo o conteúdo abaixo, desde <!DOCTYPE html> até </html>.


<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>CHAGAS INFO</title>
<style>
:root{--azul:#123047;--azul2:#176b87;--verde:#168477;--fundo:#f3f6f8}
*{box-sizing:border-box}
body{margin:0;background:var(--fundo);font:15px Arial;color:#20313d}
header{background:linear-gradient(120deg,#102d43,#176b87);color:white;padding:24px}
header h1{margin:0;font-size:27px}
header p{margin:5px 0 0}
nav{display:flex;overflow:auto;background:white;padding:10px;gap:5px;position:sticky;top:0;z-index:5}
button{cursor:pointer;border:0;border-radius:8px;padding:11px 15px;background:var(--azul2);color:white;font-weight:bold}
nav button{background:#e8f0f3;color:var(--azul)}
nav button.active{background:var(--azul2);color:white}
main{max-width:1150px;margin:22px auto;padding:0 14px}
.page{display:none}.page.active{display:block}
.hero{background:var(--azul);color:white;border-radius:14px;padding:25px;display:grid;grid-template-columns:1fr 1fr;gap:20px}
.hero h2{font-size:28px}
.foto{background:#dce8eb;color:#234;text-align:center;padding:35px 10px;border-radius:10px;display:flex;align-items:center;justify-content:center}
.foto img{max-width:100%;max-height:230px;object-fit:cover}
.card,.stat{background:white;border:1px solid #dce5e9;border-radius:12px;padding:17px;margin:15px 0}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.stat strong{display:block;font-size:26px;color:var(--azul)}
.stat small{color:#657783}
h2{color:var(--azul)}h3{color:var(--azul)}
.row{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.row3{grid-template-columns:repeat(3,1fr)}
.field{margin-bottom:12px}
label{display:block;font-weight:bold;font-size:13px;margin-bottom:5px}
input,select,textarea{width:100%;padding:11px;border:1px solid #cbd8de;border-radius:7px;font:inherit;background:white}
textarea{min-height:75px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.green{background:var(--verde)}
.secondary{background:#e8f0f3;color:var(--azul)}
table{width:100%;border-collapse:collapse;min-width:600px}
th,td{text-align:left;padding:10px;border-bottom:1px solid #ddd;font-size:13px}
th{background:#edf3f5;color:var(--azul)}
.table{overflow:auto}
.pitlist{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.pit{background:white;padding:16px;border:1px solid #dce5e9;border-radius:10px}
.pill{background:#e5f1f4;color:#15566d;border-radius:20px;padding:5px 10px;font-size:12px}
.notice{background:#fff8e6;padding:12px;border-radius:8px;font-size:13px}
.hidden{display:none}
footer{text-align:center;padding:25px;color:#657783}
@media(max-width:700px){.hero,.row,.row3,.pitlist{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr)}}
</style>
</head>
<body>
<header>
<h1>CHAGAS INFO</h1>
<p>Vigilância em Saúde • São Sebastião do Paraíso – MG</p>
</header>

<nav>
<button class="active" onclick="pagina('inicio',this)">Início</button>
<button onclick="pagina('registros',this)">Registros</button>
<button onclick="pagina('pits',this)">PITs</button>
<button onclick="pagina('mapas',this)">Mapas e RGs</button>
<button onclick="pagina('laboratorio',this)">Laboratório</button>
<button onclick="pagina('relatorios',this)">Relatórios</button>
</nav>

<main>
<section id="inicio" class="page active">
<div class="hero">
<div>
<span class="pill">VIGILÂNCIA MUNICIPAL</span>
<h2>Vigilância de triatomíneos</h2>
<p>Controle e acompanhamento da vigilância ativa e passiva da Doença de Chagas.</p>
<button class="green" onclick="pagina('registros')">Novo registro</button>
</div>
<div class="foto">
<div>
<strong>Panstrongylus megistus</strong>
<p>Fotografia da espécie</p>
<p>Inserir imagem identificada na pasta assets do site.</p>
</div>
</div>
</div>

<div class="grid">
<div class="stat"><small>Registros</small><strong id="totalReg">0</strong></div>
<div class="stat"><small>PITs cadastrados</small><strong id="totalPit">0</strong></div>
<div class="stat"><small>Visitas do mês</small><strong id="totalVis">0</strong></div>
<div class="stat"><small>Exemplares positivos</small><strong id="totalPos">0</strong></div>
</div>
<div class="card">
<h3>Acesso rápido</h3>
<div class="actions">
<button onclick="pagina('pits')">Cadastrar PIT</button>
<button onclick="pagina('registros')">Registrar barbeiro</button>
<button onclick="pagina('relatorios')">Relatórios</button>
</div>
</div>
<div class="notice">Atenção: esta versão armazena dados apenas no navegador utilizado. Ainda não possui banco de dados compartilhado entre os agentes.</div>
</section>

<section id="registros" class="page">
<h2>Registro de triatomíneos</h2>
<p>Cadastro único para vigilância passiva e vigilância ativa.</p>
<div class="card">
<form id="formReg">
<div class="row row3">
<div class="field"><label>Modalidade</label>
<select id="modalidade"><option>Passiva – PIT</option><option>Ativa – campo</option></select></div>
<div class="field"><label>Data da captura</label><input id="data" type="date" required></div>
<div class="field"><label>Área</label><select id="area"><option>Urbana</option><option>Rural</option></select></div>
</div>
<div class="row row3">
<div class="field"><label>Localidade</label><input id="localidade"></div>
<div class="field"><label>RG</label><input id="rg"></div>
<div class="field"><label>Imóvel</label><input id="imovel"></div>
</div>
<div class="row row3">
<div class="field"><label>PIT relacionado</label><select id="pitReg"></select></div>
<div class="field"><label>Espécie</label><input id="especie" placeholder="Ex.: Panstrongylus megistus"></div>
<div class="field"><label>Agente responsável</label><input id="agente"></div>
</div>
<h3>Quantidade de exemplares</h3>
<div class="row">
<div class="field"><label>Adultos capturados</label><input id="adultos" type="number" min="0" value="0"></div>
<div class="field"><label>Ninfas capturadas</label><input id="ninfas" type="number" min="0" value="0"></div>
<div class="field"><label>Adultos positivos</label><input id="adultosPos" type="number" min="0" value="0"></div>
<div class="field"><label>Ninfas positivas</label><input id="ninfasPos" type="number" min="0" value="0"></div>
</div>
<h3>Local de captura</h3>
<div class="row">
<div class="field"><label>Ambiente</label>
<select id="ambiente"><option value="">Selecione</option><option>INTRA</option><option>PERI</option></select></div>
<div class="field"><label>Local específico</label><select id="localEsp"><option>Selecione o ambiente</option></select></div>
</div>
<div class="row row3">
<div class="field"><label>Resultado laboratorial</label><select id="resultado"><option>Pendente</option><option>Positivo</option><option>Negativo</option><option>Não realizado</option></select></div>
<div class="field"><label>Envio ao laboratório</label><input id="envio" type="date"></div>
<div class="field"><label>Data do resultado</label><input id="dataRes" type="date"></div>
</div>
<div class="row">
<div class="field"><label>Latitude</label><input id="lat"></div>
<div class="field"><label>Longitude</label><input id="lng"></div>
</div>
<div class="field"><label>Observações</label><textarea id="obs"></textarea></div>
<button class="green">Salvar registro</button>
</form>
</div>
<div class="card">
<h3>Registros cadastrados</h3>
<div class="table"><table><thead><tr><th>Data</th><th>Modalidade</th><th>Área</th><th>Espécie</th><th>Adultos</th><th>Ninfas</th><th>Resultado</th></tr></thead><tbody id="listaReg"></tbody></table></div>
</div>
</section>

<section id="pits" class="page">
<h2>PITs – Postos de Informação de Triatomíneos</h2>
<p>Cadastre os postos e acompanhe as visitas mensais individualmente.</p>
<div class="card">
<h3>Cadastrar novo PIT</h3>
<form id="formPit">
<div class="row row3">
<div class="field"><label>Número do PIT *</label><input id="codigoPit" required></div>
<div class="field"><label>Responsável *</label><input id="responsavel" required></div>
<div class="field"><label>Telefone</label><input id="telefone"></div>
</div>
<div class="row row3">
<div class="field"><label>Área</label><select id="areaPit"><option>Urbana</option><option>Rural</option></select></div>
<div class="field"><label>Localidade</label><input id="localPit"></div>
<div class="field"><label>RG</label><input id="rgPit"></div>
</div>
<div class="row">
<div class="field"><label>Endereço / referência</label><input id="endPit"></div>
<div class="field"><label>Data de implantação</label><input id="dataPit" type="date"></div>
</div>
<div class="field"><label>Situação</label><select id="situacaoPit"><option>Ativo</option><option>Inativo</option></select></div>
<button class="green">Cadastrar PIT</button>
</form>
</div>

<div class="card">
<h3>Postos cadastrados</h3>
<div id="listaPits" class="pitlist"></div>
</div>

<div id="detalhePit" class="card hidden">
<div class="actions">
<h3 id="tituloPit">Detalhes do PIT</h3>
<button class="secondary" onclick="fecharPit()">Fechar</button>
</div>
<p id="infoPit"></p>
<h3>Visita mensal</h3>
<form id="formVisita">
<input type="hidden" id="idPitVis">
<div class="row row3">
<div class="field"><label>Data da visita</label><input id="dataVis" type="date" required></div>
<div class="field"><label>Competência mensal</label><input id="compVis" type="month" required></div>
<div class="field"><label>Agente responsável</label><input id="agenteVis" required></div>
</div>
<div class="row row3">
<div class="field"><label>Recebeu barbeiros?</label><select id="houveVis"><option>Não</option><option>Sim</option></select></div>
<div class="field"><label>Adultos recebidos</label><input id="adultosVis" type="number" min="0" value="0"></div>
<div class="field"><label>Ninfas recebidas</label><input id="ninfasVis" type="number" min="0" value="0"></div>
</div>
<div class="row">
<div class="field"><label>Espécie identificada</label><input id="especieVis"></div>
<div class="field"><label>Encaminhamento</label><select id="encVis"><option>Não se aplica</option><option>Encaminhado</option><option>Pendente</option></select></div>
</div>
<div class="field"><label>Observações</label><textarea id="obsVis"></textarea></div>
<button class="green">Salvar visita mensal</button>
</form>
<h3>Histórico de visitas</h3>
<div class="table"><table><thead><tr><th>Competência</th><th>Data</th><th>Agente</th><th>Barbeiros?</th><th>Adultos</th><th>Ninfas</th><th>Espécie</th></tr></thead><tbody id="historico"></tbody></table></div>
</div>
</section>

<section id="mapas" class="page">
<h2>Mapas e RGs</h2>
<div class="row">
<div class="card"><h3>RGs urbanos</h3><p>Área para mapas e registros geográficos urbanos.</p></div>
<div class="card"><h3>RGs rurais</h3><p>Área para mapas e registros geográficos rurais.</p></div>
</div>
<div class="notice">A importação dos mapas do My Maps será acrescentada na próxima etapa. Esta seção ainda é apenas estrutural.</div>
</section>

<section id="laboratorio" class="page">
<h2>Laboratório</h2>
<div class="table"><table><thead><tr><th>Data</th><th>Espécie</th><th>Adultos positivos</th><th>Ninfas positivas</th><th>Resultado</th></tr></thead><tbody id="listaLab"></tbody></table></div>
</section>

<section id="relatorios" class="page">
<h2>Relatórios e estatísticas</h2>
<div class="card">
<div id="resumo"></div>
<div class="actions">
<button onclick="exportar('reg')">Exportar registros CSV</button>
<button class="secondary" onclick="exportar('pit')">Exportar PITs CSV</button>
<button class="secondary" onclick="exportar('vis')">Exportar visitas CSV</button>
</div>
</div>
</section>
</main>

<footer>CHAGAS INFO • Vigilância da Doença de Chagas</footer>

<script>
const $=id=>document.getElementById(id);
const ler=k=>JSON.parse(localStorage.getItem('chagas_'+k)||'[]');
const gravar=(k,v)=>localStorage.setItem('chagas_'+k,JSON.stringify(v));
let regs=ler('registros'),pits=ler('pits'),visitas=ler('visitas'),pitAtual=null;

function pagina(id,botao){
document.querySelectorAll('.page').forEach(x=>x.classList.toggle('active',x.id===id));
document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));
if(botao)botao.classList.add('active');
atualizar();
window.scrollTo(0,0);
}
function texto(id){return $(id).value}
function seguro(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}

$('ambiente').onchange=()=>{
let op=$('ambiente').value==='INTRA'?['Quarto','Sala','Banheiro','Cozinha','Outro']:['Galinheiro','Chiqueiro','Curral','Outro'];
$('localEsp').innerHTML=op.map(x=>`<option>${x}</option>`).join('');
};

$('formReg').onsubmit=e=>{
e.preventDefault();
let r={
id:Date.now(),modalidade:texto('modalidade'),data:texto('data'),
area:texto('area'),localidade:texto('localidade'),rg:texto('rg'),
imovel:texto('imovel'),pit:texto('pitReg'),especie:texto('especie'),
agente:texto('agente'),adultos:+texto('adultos'),ninfas:+texto('ninfas'),
adultosPos:+texto('adultosPos'),ninfasPos:+texto('ninfasPos'),
ambiente:texto('ambiente'),localEsp:texto('localEsp'),
resultado:texto('resultado'),envio:texto('envio'),dataRes:texto('dataRes'),
lat:texto('lat'),lng:texto('lng'),obs:texto('obs')
};
if(r.adultosPos>r.adultos||r.ninfasPos>r.ninfas){alert('Positivos não podem superar o total capturado.');return}
regs.push(r);gravar('registros',regs);e.target.reset();
atualizar();alert('Registro salvo neste navegador.');
};

$('formPit').onsubmit=e=>{
e.preventDefault();
let codigo=texto('codigoPit').trim();
if(pits.some(p=>p.codigo.toLowerCase()===codigo.toLowerCase())){alert('Código de PIT já cadastrado.');return}
pits.push({
id:Date.now(),codigo,responsavel:texto('responsavel'),
telefone:texto('telefone'),area:texto('areaPit'),local:texto('localPit'),
rg:texto('rgPit'),end:texto('endPit'),data:texto('dataPit'),
situacao:texto('situacaoPit')
});
gravar('pits',pits);e.target.reset();atualizar();alert('PIT cadastrado.');
};

function abrirPit(id){
pitAtual=id;
let p=pits.find(x=>x.id===id);
$('detalhePit').classList.remove('hidden');
$('tituloPit').textContent='PIT '+p.codigo;
$('infoPit').textContent='Responsável: '+p.responsavel+' | '+p.area+' | '+p.local+' | RG: '+p.rg;
$('idPitVis').value=id;
historicoPit();
$('detalhePit').scrollIntoView({behavior:'smooth'});
}
function fecharPit(){$('detalhePit').classList.add('hidden');pitAtual=null}

function historicoPit(){
let arr=visitas.filter(v=>v.pitId===pitAtual).sort((a,b)=>b.competencia.localeCompare(a.competencia));
$('historico').innerHTML=arr.map(v=>`<tr><td>${seguro(v.competencia)}</td><td>${seguro(v.data)}</td><td>${seguro(v.agente)}</td><td>${seguro(v.houve)}</td><td>${v.adultos}</td><td>${v.ninfas}</td><td>${seguro(v.especie)}</td></tr>`).join('')||'<tr><td colspan="7">Nenhuma visita cadastrada.</td></tr>';
}

$('formVisita').onsubmit=e=>{
e.preventDefault();
let competencia=texto('compVis');
if(visitas.some(v=>v.pitId===pitAtual&&v.competencia===competencia)){alert('Já existe visita para esse mês neste PIT.');return}
visitas.push({
id:Date.now(),pitId:pitAtual,data:texto('dataVis'),
competencia,agente:texto('agenteVis'),houve:texto('houveVis'),
adultos:+texto('adultosVis'),ninfas:+texto('ninfasVis'),
especie:texto('especieVis'),encaminhamento:texto('encVis'),
obs:texto('obsVis')
});
gravar('visitas',visitas);e.target.reset();
$('idPitVis').value=pitAtual;
$('adultosVis').value=$('ninfasVis').value=0;
historicoPit();atualizar();alert('Visita mensal salva.');
};

function atualizar(){
$('totalReg').textContent=regs.length;
$('totalPit').textContent=pits.length;
let mes=new Date().toISOString().slice(0,7);
$('totalVis').textContent=visitas.filter(v=>v.competencia===mes).length;
$('totalPos').textContent=regs.reduce((s,r)=>s+r.adultosPos+r.ninfasPos,0);

$('pitReg').innerHTML='<option value="">Não se aplica</option>'+pits.map(p=>`<option value="${p.id}">${seguro(p.codigo)} – ${seguro(p.local)}</option>`).join('');

$('listaReg').innerHTML=regs.slice().reverse().map(r=>`<tr><td>${seguro(r.data)}</td><td>${seguro(r.modalidade)}</td><td>${seguro(r.area)}</td><td>${seguro(r.especie)}</td><td>${r.adultos}</td><td>${r.ninfas}</td><td>${seguro(r.resultado)}</td></tr>`).join('')||'<tr><td colspan="7">Nenhum registro.</td></tr>';

$('listaLab').innerHTML=regs.filter(r=>r.resultado==='Positivo'||r.resultado==='Negativo').map(r=>`<tr><td>${seguro(r.data)}</td><td>${seguro(r.especie)}</td><td>${r.adultosPos}</td><td>${r.ninfasPos}</td><td>${seguro(r.resultado)}</td></tr>`).join('')||'<tr><td colspan="5">Sem resultados.</td></tr>';

$('listaPits').innerHTML=pits.map(p=>{
let n=visitas.filter(v=>v.pitId===p.id).length;
return `<div class="pit"><h3>PIT ${seguro(p.codigo)}</h3><p>${seguro(p.responsavel)}<br>${seguro(p.area)} – ${seguro(p.local)}<br>${n} visita(s)</p><span class="pill">${seguro(p.situacao)}</span><p><button onclick="abrirPit(${p.id})">Abrir PIT / visitas</button></p></div>`;
}).join('')||'<p>Nenhum PIT cadastrado.</p>';

$('resumo').innerHTML=`<p>Total de registros: <b>${regs.length}</b></p>
<p>PITs cadastrados: <b>${pits.length}</b></p>
<p>Visitas registradas: <b>${visitas.length}</b></p>
<p>Vigilância passiva: <b>${regs.filter(r=>r.modalidade.startsWith('Passiva')).length}</b></p>
<p>Vigilância ativa: <b>${regs.filter(r=>r.modalidade.startsWith('Ativa')).length}</b></p>`;
}

function exportar(tipo){
let arr=tipo==='reg'?regs:tipo==='pit'?pits:visitas;
if(!arr.length){alert('Não há dados para exportar.');return}
let cols=[...new Set(arr.flatMap(o=>Object.keys(o)))];
let q=v=>'"'+String(v??'').replace(/"/g,'""')+'"';
let csv='\uFEFF'+[cols.map(q).join(';'),...arr.map(o=>cols.map(k=>q(o[k])).join(';'))].join('\n');
let a=document.createElement('a');
a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8'}));
a.download='chagas-info-'+tipo+'.csv';a.click();
URL.revokeObjectURL(a.href);
}
atualizar();
</script>
</body>
</html>
