# Os Jesuítas e a Geopolítica Mundial — Dossiê Histórico e Bibliográfico

Site interativo e dinâmico com estética **Nocturne** (fundo preto com superfícies translúcidas em *glassmorphism*), dedicado à análise das narrativas geopolíticas, polêmicas históricas e estudos historiográficos envolvendo a Companhia de Jesus.

---

## ✨ Funcionalidades Principais

- **Controle de Transparência em Tempo Real**: Ajuste dinâmico da opacidade das superfícies de vidro preto (`45%` a `94%`, padrão `72%`).
- **Mapa Geopolítico Vetorial Interativo (`#mapa-geopolitico`)**: Visualização em D3.js + TopoJSON com filtros por eixo regional (*Visão Global*, *Eixo Roma–Turim–Europa*, *Expulsões & Atlântico*, *Eixo EUA–México*), coordenadas geográficas, citações e referências às fontes.
- **Análise de Mecanismos e Casos (`#mecanismos`)**: Abas interativas detalhando relatos históricos e testemunhos (*Jacopo Leone*, *Giacinto Achilli* e *Luigi Desanctis & Piazza del Gesù*).
- **Cronologia Visual (`#cronologia`)**: Gráfico cronológico em Chart.js e linha do tempo sobre as ondas de expulsão (1754–1773), a restauração da Ordem (1814) e seus desdobramentos modernos.
- **Contraponto Historiográfico (`#historiografia`)**: Grade comparativa que contrasta alegações da literatura polêmica/conspiratória com análises historiográficas acadêmicas.
- **Repertório Bibliográfico Pesquisável (`#bibliografia`)**: Busca por texto, filtro de itens salvos e campo para anotações pessoais persistidas na sessão.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi estruturado como uma aplicação web estática de arquivo único (**HTML5 + CSS3 + Vanilla JS**), sem necessidade de processo de *build* ou servidor backend:

- **D3.js (`v7.9.0`)** & **TopoJSON Client (`v3.1.0`)** — Renderização do mapa vetorial e projeções geográficas.
- **Chart.js (`v4.5.1`)** — Gráfico cronológico interativo.
- **Lucide Icons (`v1.43.0`)** — Iconografia vetorial.
- **Google Fonts** — Tipografia com `EB Garamond`, `Plus Jakarta Sans` e `JetBrains Mono`.

---

## 🚀 Como Executar Localmente ou Publicar no GitHub Pages

### Executar localmente

1. Renomeie o arquivo HTML exportado para `index.html` na raiz do repositório.
2. Abra o arquivo diretamente no navegador ou inicie um servidor local simples:

```bash
# Usando Python 3
python3 -m http.server 8000
```

Acesse `http://localhost:8000` no navegador.

### Publicar no GitHub Pages

1. Faça o *commit* do arquivo `index.html` e deste `README.md` para o seu repositório no GitHub:

```bash
git clone https://github.com/<seu-usuario>/<nome-do-repositorio>.git
cd <nome-do-repositorio>
git add index.html README.md
git commit -m "Adiciona site interativo e README"
git push origin main
```

2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde alguns instantes para que a URL pública seja gerada.

---

## 📚 Fontes e Bibliografia de Referência

### Fontes Audiovisuais (Série Documental)
- *Jesuits, Part 1: Jesuits Are Not What They Seem*
- *Jesuits, Part 2: What They Said in Secret*
- *Jesuits, Part 3: Secrets of the G*
- *Jesuits, Part 4: Out of the Shadows*
- *Jesuits, Part 5: Jesuits' Plans for England*
- *Jesuits, Part 6: Jesuits and the End Times*

### Geopolítica e Narrativas de Intriga
- **SAUSSY, F. Tupper.** *Rulers of Evil: Useful Knowledge About Governing Bodies*. HarperCollins / edições independentes, 2001.
- **PARIS, Edmond.** *The Secret History of the Jesuits*. Chick Publications, 1975/1982 (traduzido do francês).

### Literatura Conspiratória e Polêmica Histórica
- **ZAHOROWSKI, Hieronim** (atribuição tradicional). *Monita privata / Monita secreta Societatis Jesu* (c. 1612–1614; texto apócrifo).
- **MORSE, Samuel F. B.** *Foreign Conspiracy Against the Liberties of the United States*. 1835.
- **STEINMETZ, Andrew.** *The Novitiate, or, A Year Among the English Jesuits*. Londres, 1846.
- **MCCARTY, Burke.** *The Suppressed Truth About the Assassination of Abraham Lincoln*. Washington, 1922.

### Estudos Historiográficos sobre o Mito
- **CUBITT, Geoffrey.** *The Jesuit Myth: Conspiracy Theory and Politics in Nineteenth-Century France*. Oxford University Press, 1993.
- **PAVONE, Sabina.** *The Wily Jesuits and the Monita Secreta: The Forged Secret Instructions of the Jesuits, Myth and Reality*. Institute of Jesuit Sources, 2005.
- **VAN KLEY, Dale K.** *Reform Catholicism and the International Suppression of the Jesuits in Enlightenment Europe*. Yale University Press, 2018.

---

## 📁 Estrutura Sugerida do Repositório

```text
.
├── index.html   # Aplicação web interativa completa (HTML, CSS e JS)
└── README.md    # Documentação do projeto
```
