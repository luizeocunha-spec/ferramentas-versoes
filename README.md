# Central de Ferramentas

Um único programa para Windows que reúne as ferramentas de apoio contábil e fiscal:
transcrição de SPED ECD e MANAD, conversão de PDF para Excel, cruzamento de notas
com a contabilidade, consulta ao Simples Nacional e outras. Ele se atualiza sozinho.

---

## 1. Baixar e instalar

> ### ⚠️ Antes de baixar: o Windows pode mostrar um aviso
>
> O instalador ainda não tem assinatura digital, então o Windows desconfia dele ao
> abrir. Isso acontece antes de o instalador começar, e o que fazer depende do aviso:
>
> | Aviso que aparece | O que fazer |
> |---|---|
> | Tela azul *"O Windows protegeu o computador"* | É esperado. Clique em **Mais informações** e depois em **Executar assim mesmo**. |
> | *"Uma política de Controle de Aplicativo bloqueou este arquivo"* | É o **Controle Inteligente de Aplicativos** do Windows, que não deixa liberar o arquivo. **Fale com o responsável pela Central** antes de mexer em qualquer configuração. |
>
> Para saber se o Controle Inteligente está ligado no seu computador: **Segurança do
> Windows → Controle de aplicativos e navegador → Controle Inteligente de Aplicativos**
> (os nomes podem variar um pouco conforme a versão do Windows). Não o desligue por
> conta própria: em muitas versões, depois de desligado, ele só volta reinstalando o
> Windows.

1. **Baixe o instalador** (sempre a versão mais nova):
   **[Central_Setup.exe](https://github.com/luizeocunha-spec/ferramentas-versoes/releases/latest/download/Central_Setup.exe)**
   (cerca de 58 MB).
2. **Abra o arquivo baixado.** Se aparecer a tela azul *"O Windows protegeu o
   computador"*, clique em **Mais informações** e depois em **Executar assim mesmo**
   (veja o quadro acima).
3. **Siga o instalador:** marque *"Criar atalho na Área de Trabalho"* se quiser o ícone,
   clique em **Avançar → Instalar → Concluir**.
   - Não precisa ser administrador do computador.
   - O programa é instalado na sua pasta de usuário (`%LOCALAPPDATA%\CentralFerramentas`).
4. **Pronto.** A Central abre ao terminar. Depois, abra pelo atalho **Central de
   Ferramentas** na Área de Trabalho ou no Menu Iniciar.

### Requisitos

- Windows 10 ou 11, 64 bits.
- **Microsoft Excel instalado** para os programas que salvam em `.xlsb`
  (SPED ECD, MANAD, Extrator NF e Cruzamento).
- Internet só para baixar atualizações e para o Simples Lookup buscar as bases da Receita.

---

## 2. Atualizações

Ao abrir, a Central confere se há versão nova:

- **Há versão nova:** ela pergunta se você quer atualizar. Aceitando, baixa só o que
  mudou e reabre já atualizada. Recusando, abre a versão atual e pergunta de novo na
  próxima versão.
- **Versão com defeito retirada:** a troca é feita automaticamente.
- **Sem internet:** abre normalmente a versão que já está instalada.

Não é preciso baixar o instalador de novo para atualizar.

---

## 3. Como usar a Central

A tela inicial mostra um cartão para cada ferramenta, cada uma com sua cor.
Clique em **Abrir ▶** no cartão para abrir a ferramenta numa janela própria. Você pode
deixar várias abertas ao mesmo tempo.

Todas as ferramentas seguem o mesmo jeito de usar: **escolher o arquivo → ajustar as
opções → clicar no botão de processar**. O resultado é salvo como um arquivo **novo**,
e o arquivo original nunca é alterado.

---

## 4. As ferramentas

### 📄 PDF → Excel (Contábil)
Converte **Livro Razão** e **Balancete** em PDF para planilha.

1. Em **Arquivo PDF**, clique em **Selecionar…** e escolha o PDF.
2. Em **Salvar Excel como**, escolha onde salvar o `.xlsx`.
3. Em **Tipo de PDF**, deixe **Detectar automaticamente** ou escolha *Livro Razão*,
   *Balancete*, *Genérico* ou *Tabelas (seções)* se a detecção errar.
4. Clique em **Converter**.

> O PDF precisa ter texto selecionável. PDF escaneado (imagem) não é lido.
> Em caso de erro, o botão **Copiar erro** copia a mensagem para você enviar ao suporte.

### 📊 SPED ECD (Escrituração)
Transcreve arquivos **SPED ECD (.txt)** para Excel, um bloco por aba.

1. Clique em **+ Adicionar arquivos** e escolha um ou vários `.txt` da ECD.
2. Deixe marcado **Detectar automaticamente** o leiaute (recomendado), ou desmarque
   e escolha o leiaute manualmente.
3. Opcional: **Exportar registros não mapeados** inclui registros sem layout conhecido,
   em colunas genéricas.
4. Clique em **SELECIONAR DESTINO E PROCESSAR** e escolha o nome do arquivo
   (padrão `SPED_ECD_CONSOLIDADO.xlsb`).

> Arquivos muito grandes são divididos em partes (`_P2.xlsb`, `_P3.xlsb`, …).

### 🔍 Extrator NF (Notas Fiscais)
Lê o **histórico/observação** dos lançamentos e extrai o **número da nota fiscal**.

1. Clique em **📂** e escolha a planilha (`.xls`, `.xlsx` ou `.xlsb`).
2. Clique em **Processar ▶**.

O programa procura, em cada aba, a coluna **Histórico** ou **Observação**. Ele salva, ao
lado do original, `<nome>_tratado.xlsx` e `<nome>_tratado.xlsb` com a coluna do
número da NF.

### 📎 Junta PDF (Documentos)
Junta vários PDFs num só, escolhendo as páginas de cada um.

1. Clique em **➕ Adicionar PDFs**.
2. Opcional: clique em **📄 Páginas…** para escolher as páginas de cada arquivo
   (ex.: `1-3, 5, 7-9`; vazio = todas).
3. Opcional: marque **🎨 Converter para escala de cinza** (mais lento).
4. Clique em **💾 Exportar PDF unificado** e escolha o nome
   (padrão `documento_unificado.pdf`).

Use **🗑 Remover** e **🧹 Limpar** para ajustar a lista, e **⏹ Cancelar** para
interromper.

### 📋 MANAD (Escrituração)
Transcreve arquivos **MANAD (.txt)** para Excel.

1. Clique em **+ Adicionar arquivos** e escolha um ou vários `.txt`.
2. Opcional: **Exportar registros não mapeados**.
3. Clique em **SELECIONAR DESTINO E PROCESSAR** e escolha o nome
   (padrão `MANAD_CONSOLIDADO.xlsb`).
4. Na janela **Registros a exportar**, marque os registros desejados (há pesquisa e
   *Selecionar todos*) e clique em **Confirmar**.

### 📅 Período (Datas)
Cria a coluna **período** (1º dia do mês) a partir de uma coluna de data.

1. Clique em **Procurar…** e escolha a planilha (`.xlsx`, `.xls` ou `.xlsb`).
2. Escolha a **coluna de data**. Ela é aplicada em todas as abas que tiverem essa
   coluna, e as abas sem ela são copiadas sem alteração.
3. Clique em **Converter**.

O resultado é salvo ao lado do original como `<nome>_periodo.xlsx`.

### 🔄 XLS → XLSX (Conversão)
Converte planilhas antigas `.xls` (inclusive do Excel 2.x) para `.xlsx`, em lote.

1. Clique em **+ Adicionar arquivos** e escolha os `.xls`.
2. Clique em **Converter todos**.

Cada arquivo vira um `.xlsx` com o mesmo nome, na mesma pasta. O quadro **Log** mostra
o resultado de cada um.

### ⚡ Cruzamento (EFD × ECD)
Liga as **notas da EFD-Contribuições** às **contas contábeis da ECD**.

**Entradas:**
- **ECD:** a planilha gerada pela ferramenta **SPED ECD** (abas do I250).
- **Contribuições:** a exportação do TaxAdmin (abas C100, A100, D100, C500).

**Passos:**
1. Selecione o arquivo da ECD e o das Contribuições.
2. Clique em **Processar (xlsx + xlsb)**.

As notas são ligadas por **período + número do documento + valor**. O programa testa o
valor total e o valor líquido de impostos. Os **dois** arquivos de entrada são salvos de
novo com 6 colunas à frente: *Coluna Link, CTA SINT, Descrição CTA SINT, CTA ANALÍTICA,
Descrição CTA ANALÍTICA, Retorno*. Os nomes ficam como `<nome>_tratado_1.xlsx` /
`.xlsb`, e o número sobe a cada nova rodada.

### 🏪 Fornecedor (Histórico)
Extrai o **nome do fornecedor** do histórico contábil.

1. Em **Arquivo de entrada**, escolha a planilha (`.xlsb`, `.xlsx`, `.xlsm`, `.xls` ou
   `.csv`).
2. O **Arquivo de saída** é preenchido sozinho (`<nome> - FORNECEDORES.xlsx`); use
   **Salvar como…** para mudar.
3. Em **Abas a processar**, marque as abas (*Marcar todas* / *Desmarcar todas*).
4. Clique em **Processar**. O andamento aparece em **Registro**.

### 🔎 Simples Lookup
Para uma planilha de **CNPJs**, consulta os dados abertos da Receita Federal e informa:
- situação no **Simples Nacional** e **MEI** (com o período);
- **regime tributário ano a ano** (Lucro Real, Presumido, Arbitrado, Imune/Isenta);
- o motivo de quem não aparece em base nenhuma.

1. Clique em **Selecionar arquivo…** e escolha a planilha. Todas as abas com coluna de
   CNPJ são processadas.
2. Opções:
   - **Classificar por DADOS ABERTOS**: explica os CNPJs ausentes sem usar API. Na
     primeira vez, baixa cerca de 7 a 8 GB, que ficam guardados para as próximas
     rodadas.
   - **Atualizar bases**: baixa de novo a competência mais recente da Receita. Use só
     quando quiser dados mais novos, porque demora.
   - **Dados adicionais**: inclui endereço da matriz + código IBGE do município, e/ou
     o CNAE.
3. Clique em **INICIAR**.

O resultado é salvo ao lado da planilha como `<nome>_COMPLETO.xlsx` (ou `_COMPLETO_1`,
`_COMPLETO_2`… se o nome já existir).

> A primeira rodada é lenta, porque baixa e indexa as bases da Receita. Depois disso,
> as consultas levam segundos.

### 🧮 Calculadora (CBS / IBS)
Calcula CBS e IBS da Reforma Tributária pela calculadora oficial da Receita.

> **Instalação à parte:** esta ferramenta depende da Calculadora da Receita (Java),
> que não vem no instalador da Central. Sem ela, o cartão avisa que a calculadora não
> foi encontrada. Fale com o responsável pela Central para instalar.

### 💥 Big Bang (Cruzamentos fiscais)
Cruza de uma vez a ECD, a EFD ICMS-IPI e a EFD-Contribuições.

> **Programa à parte:** o Big Bang tem instalador e atualizações próprios. Se ele não
> estiver instalado, o cartão mostra *"Não instalado"* e, ao clicar, oferece o
> **Baixar instalador** e o link da página dele:
> **[big-bang-versoes](https://github.com/luizeocunha-spec/big-bang-versoes)**.
> Depois de instalado, o cartão mostra a versão e abre o Big Bang, que se atualiza
> sozinho ao abrir.

---

## 5. Problemas comuns

| Situação | O que fazer |
|---|---|
| *"O Windows protegeu o computador"* ao instalar | **Mais informações → Executar assim mesmo**. |
| *"Uma política de Controle de Aplicativo bloqueou este arquivo"* | Controle Inteligente de Aplicativos ligado: fale com o responsável pela Central (veja o quadro do item 1). |
| Erro ao salvar: arquivo em uso | Feche o arquivo de saída no Excel e tente de novo. |
| PDF → Excel não converte | Confira se o PDF tem texto selecionável (não escaneado). |
| `.xlsb` não é gerado | É preciso ter o Microsoft Excel instalado. |
| A Central não abre depois de atualizar | Instale de novo pelo link do passo 1. Seus arquivos não são apagados. |

## 6. Componentes de terceiros

O instalador inclui o Python e o [Poppler](https://poppler.freedesktop.org/)
(binários de [poppler-windows](https://github.com/oschwartz10612/poppler-windows)),
software livre sob a licença GPL, usado para ler e converter PDFs.

## 7. Desinstalar

**Configurações do Windows → Aplicativos → Aplicativos instalados → Central de
Ferramentas → Desinstalar.**
