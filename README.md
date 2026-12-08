# Painel do RH – Poupatempo da Saúde

Tela em que o RH do Poupatempo da Saúde (Santo André) vê e responde os pedidos de férias, banco de horas e troca de horário que os funcionários da FUABC enviam pela Intranet.

- Endereço: https://tipoupatempo.github.io/painel-rh/
- Na Intranet, a tela aparece dentro da página "Painel do RH" (plugin Advanced iFrame).

## Como funciona

A tela é uma página HTML estática, publicada pelo GitHub Pages. Ela não guarda dados nem senhas. Os pedidos ficam numa planilha Google, e a tela fala com o Apps Script "Pedidos RH" por `fetch`, sem o login do Google do navegador (`credentials: 'omit'`). Com contas Google conectadas no Chrome, o app servido pelo próprio Google dava "Não foi possível abrir o arquivo"; por isso a tela fica aqui.

1. Cada pessoa entra com o próprio usuário (o e-mail da Prefeitura sem o "@santoandre.sp.gov.br", ex.: `kgcoliveira`; o e-mail inteiro também serve) e senha. As contas ficam na aba "Usuários" da planilha, com a senha embaralhada (SHA-256 com sal), nunca em texto. Depois de 5 senhas erradas, aquela pessoa fica bloqueada por 15 minutos. A sessão vale até 6 horas ou até clicar em **Sair**.
   - **Primeiro acesso:** a conta nova recebe a senha inicial (propriedade `SENHA_INICIAL` do Apps Script, fora deste repositório). Ela vale 7 dias e só serve para criar a senha própria, com pelo menos 8 caracteres.
2. A aba **Pendentes** lista os pedidos sem resposta, do mais novo para o mais antigo. A aba **Todos** lista todos os pedidos.
3. **Aprovar** ou **Negar** (com confirmação) manda o e-mail de resposta ao funcionário na hora. **Em análise** só muda o status, sem e-mail. O nome da conta que respondeu vai para a coluna "Respondido por" da planilha.
4. Quem é **administrador** vê também a aba **Usuários**: cadastra e edita contas, escolhe quem **recebe e-mails** (o aviso de cada pedido novo), libera a senha de novo (esqueceu a senha ou a inicial venceu) e remove contas. O administrador não pode tirar o próprio acesso.

## Requisitos

- Navegador atual (Chrome, Edge ou Firefox). Não precisa instalar nada.
- O Apps Script "Pedidos RH" implantado como App da Web ("Executar como: Eu", "Qualquer pessoa"). O endereço dele está na variável `API` do `index.html`.

## Como alterar

1. Edite o `index.html`. O código-fonte de origem fica no projeto da Intranet (pasta `painel-rh/`), junto com o Apps Script (`pedidos-rh-apps-script/`) e a simulação de testes.
2. Publique neste repositório. O GitHub Pages atualiza em até 10 minutos. Para conferir sem cache, abra com `?v=` e um número no fim do endereço.

Se o Apps Script ganhar um endereço novo ("Nova implantação"), troque a variável `API`. Para manter o endereço, atualize por "Gerenciar implantações → Nova versão".

## Segurança e LGPD

- Nenhum dado de funcionário fica neste repositório. Os pedidos só aparecem depois da senha e saem direto da planilha.
- O endereço do Apps Script é público. Sem uma sessão válida, ele só responde "Sessão expirada".
- Cada pessoa tem a sua conta: quem sai do setor tem a conta removida pelo administrador, sem trocar a senha de ninguém.
- A senha inicial é a mesma para todas as contas novas, por isso vale só 7 dias e não abre os pedidos. Passe-a pessoalmente.

## Autoria

Desenvolvido por Kaik Gabriel Carvalho Oliveira · TI · FUABC / Prefeitura de Santo André.
