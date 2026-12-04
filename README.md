# Painel do RH – Poupatempo da Saúde

Tela em que o RH do Poupatempo da Saúde (Santo André) vê e responde os pedidos de férias, banco de horas e falta abonada que os funcionários enviam pela Intranet.

- Endereço: https://tipoupatempo.github.io/painel-rh/
- Na Intranet, a tela aparece dentro da página "Painel do RH" (plugin Advanced iFrame).

## Como funciona

A tela é uma página HTML estática, publicada pelo GitHub Pages. Ela não guarda dados nem senha. Os pedidos ficam numa planilha Google, e a tela fala com o Apps Script "Pedidos RH" por `fetch`, sem o login do Google do navegador (`credentials: 'omit'`). Com contas Google conectadas no Chrome, o app servido pelo próprio Google dava "Não foi possível abrir o arquivo"; por isso a tela fica aqui.

1. A pessoa do RH digita o nome e a senha do painel. A senha fica guardada no Apps Script, na propriedade `SENHA_PAINEL`, e nunca neste repositório. Depois de 10 senhas erradas, o acesso fica bloqueado por 15 minutos.
2. A aba **Pendentes** lista os pedidos sem resposta, do mais novo para o mais antigo. A aba **Todos** lista todos os pedidos.
3. **Aprovar** ou **Negar** (com confirmação) manda o e-mail de resposta ao funcionário na hora. **Em análise** só muda o status, sem e-mail. O nome de quem respondeu vai para a coluna "Respondido por" da planilha.

## Requisitos

- Navegador atual (Chrome, Edge ou Firefox). Não precisa instalar nada.
- O Apps Script "Pedidos RH" implantado como App da Web ("Executar como: Eu", "Qualquer pessoa"). O endereço dele está na variável `API` do `index.html`.

## Como alterar

1. Edite o `index.html`. O código-fonte de origem fica no projeto da Intranet (pasta `painel-rh/`), junto com o Apps Script (`pedidos-rh-apps-script/`) e a simulação de testes.
2. Publique neste repositório. O GitHub Pages atualiza em até 10 minutos. Para conferir sem cache, abra com `?v=` e um número no fim do endereço.

Se o Apps Script ganhar um endereço novo ("Nova implantação"), troque a variável `API`. Para manter o endereço, atualize por "Gerenciar implantações → Nova versão".

## Segurança e LGPD

- Nenhum dado de funcionário fica neste repositório. Os pedidos só aparecem depois da senha e saem direto da planilha.
- O endereço do Apps Script é público. Sem a senha, ele só responde "Senha incorreta".
- Passe a senha só para quem responde os pedidos. Se ela vazar, troque a `SENHA_PAINEL` no Apps Script.

## Autoria

Desenvolvido por Kaik Gabriel Carvalho Oliveira · TI · FUABC / Prefeitura de Santo André.
