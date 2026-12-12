# ClínicoMM — ClínicoMuitoMais

Apoio à consulta e à gestão da lista de utentes em Medicina Geral e Familiar.
Inspirado no ClínicoMais.

Este repositório serve só para distribuir as versões da aplicação. O código-fonte não está aqui.

**[Descarregar a versão mais recente](../../releases/latest)**

## O que faz

O ClínicoMM é uma aplicação de ambiente de trabalho para equipas médicas e de enfermagem dos cuidados de saúde primários. Lê a informação já registada no SClínico, no PCE e na PEM e mostra-a organizada:

- **Hoje:** a agenda do dia, as notificações por prioridade e os pendentes de cada utente.
- **Ficha do utente:** problemas, medicação e exames lado a lado, com o que mudou desde a sua última consulta.
- **Mapa de medicação:** a medicação habitual cruzada com as receitas e as dispensas, as renovações e as receitas por levantar.
- **Coortes e indicadores:** a lista por patologia e programa de saúde, e os indicadores contratualizados com os utentes em falta.
- **Referenciações:** o estado de cada pedido hospitalar.

A aplicação não escreve no SClínico. Na PEM só escreve depois de confirmação e de assinatura com o cartão profissional.

## Requisitos

- Windows, no computador do serviço onde trabalha com o SClínico, o PCE e a PEM.
- Cartão de cidadão ou cédula profissional e leitor, para as operações que pedem assinatura.
- Não precisa de instalação nem de permissões de administrador.

## Como começar

1. Descarregue o `.exe` da [versão mais recente](../../releases/latest).
2. Ponha-o numa pasta sua e abra-o. O Windows pode mostrar o aviso «O Windows protegeu o computador», porque o ficheiro não está assinado. Escolha «Mais informações» e depois «Executar mesmo assim».
3. Siga a primeira utilização guiada.

Cada versão traz também o guia «Como usar» em PDF. O mesmo guia está dentro da aplicação, no botão «Como usar» da barra lateral.

## Dados e responsabilidade

- Os dados ficam numa base cifrada, no próprio computador. Não há servidor externo nem serviço na nuvem.
- Nada é enviado para fora sem uma acção sua.
- Não é um dispositivo médico. Não faz diagnósticos, não recomenda tratamentos e não substitui o juízo clínico. Confirme sempre no sistema de origem antes de qualquer decisão.
- Versão de teste (alfa): pode ter erros. Destina-se a profissionais autorizados, com os dados dos seus próprios utentes.

## Verificar o ficheiro

As notas de cada versão indicam o SHA-256 do `.exe`. No PowerShell:

```powershell
Get-FileHash .\ClinicoAssist_v*.exe -Algorithm SHA256
```

O nome do ficheiro ainda começa por `ClinicoAssist`. Este nome interno não mudou, para a aplicação continuar a encontrar os dados já gravados.
