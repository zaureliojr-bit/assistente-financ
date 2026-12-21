# Assistente Financeiro

App web (PWA) para controlar ganhos e gastos pessoais e da loja. Funciona offline e pode ser instalado na tela inicial do celular.

- Botão **+** para lançar rápido, com sugestões a partir do histórico
- Ganhos, gastos, parcelas e contas fixas mensais (pagar direto pelo alerta)
- Lucro e margem da loja separados do saldo pessoal
- Metas de economia e resumo do ano
- Categorias personalizadas: criar, renomear, juntar, apagar e escolher a cor
- Limites por categoria, insights e gráfico mês a mês
- Visão Pessoal / Loja, busca e exportação CSV
- Backup e importação em JSON

Os dados ficam no aparelho (localStorage). Opcionalmente, o app guarda uma cópia no **Google Drive** de quem usa e sincroniza entre aparelhos.

## Publicar no GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.

## Configurar o backup no Google Drive (uma vez só)
1. Acesse https://console.cloud.google.com/ e crie um projeto (ex.: *Assistente Financeiro*).
2. Em **APIs e serviços → Biblioteca**, ative a **Google Drive API**.
3. Em **APIs e serviços → Tela de consentimento OAuth** (ou *Google Auth Platform*): tipo **Externo**, preencha nome do app e seu e-mail. Em **Usuários de teste** (Público-alvo), adicione o seu e-mail.
4. Em **Credenciais → Criar credenciais → ID do cliente OAuth**: tipo **Aplicativo da Web**. Em **Origens JavaScript autorizadas**, adicione `https://zaureliojr-bit.github.io`.
5. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`) e cole em `index.html`, na linha `var DRIVE_CLIENT_ID="";`.

O app usa a permissão `drive.file`: ele só enxerga o arquivo que ele mesmo cria (*Assistente Financeiro - dados.json*), nada mais do seu Drive.
