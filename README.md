# ClínicoMM — ClínicoMuitoMais

Apoio à consulta e à gestão da lista de utentes em Medicina Geral e Familiar.
Inspirado no ClínicoMais.

Nesta página encontra as versões publicadas da aplicação e o guia de utilização.

**[Descarregar a versão mais recente](../../releases/latest)**

## O que faz

O ClínicoMM é uma aplicação de ambiente de trabalho para equipas médicas e de enfermagem dos cuidados de saúde primários. Reúne a informação já registada no SClínico, no PCE e na PEM e apresenta-a de forma organizada:

- **Hoje:** a agenda do dia, as notificações por prioridade e os pendentes de cada utente.
- **Ficha do utente:** problemas, medicação e exames lado a lado, com o que mudou desde a última consulta.
- **Mapa de medicação:** a medicação habitual cruzada com as receitas e as dispensas, as renovações e as receitas por levantar.
- **Coortes e indicadores:** a lista por patologia e programa de saúde, e os indicadores contratualizados com os utentes em falta.
- **Referenciações:** o estado de cada pedido hospitalar.

A aplicação não escreve no SClínico. Na PEM, só escreve após confirmação e assinatura com o cartão profissional.

## Requisitos

- Windows, no computador do serviço onde trabalha com o SClínico, o PCE e a PEM.
- Cartão de cidadão ou cédula profissional, e leitor de cartões, para as operações que pedem assinatura.
- Não precisa de instalação nem de permissões de administrador.

## Como começar

1. Descarregue o `.exe` da [versão mais recente](../../releases/latest).
2. Guarde-o numa pasta sua e abra-o. Na primeira vez, o Windows pode mostrar o aviso «O Windows protegeu o computador», porque o ficheiro não tem assinatura digital. Escolha «Mais informações» e depois «Executar mesmo assim».
3. Siga a configuração guiada da primeira utilização.

Cada versão inclui o guia «Como usar» em PDF. O mesmo guia está disponível na aplicação, no botão «Como usar» da barra lateral.

## Dados e responsabilidade

- Os dados ficam guardados numa base cifrada, no próprio computador. Não há servidor externo nem serviço na nuvem.
- Nenhum dado sai do computador sem uma acção do utilizador.
- A aplicação não é um dispositivo médico. Não faz diagnósticos, não recomenda tratamentos e não substitui o juízo clínico. Confirme sempre a informação no sistema de origem.
- Esta é uma versão de teste (alfa) e pode conter erros. Destina-se a profissionais de saúde autorizados, para os utentes ao seu cuidado.

## Verificar o ficheiro

As notas de cada versão indicam o SHA-256 do `.exe`. Para o confirmar, no PowerShell:

```powershell
Get-FileHash .\ClinicoAssist_v*.exe -Algorithm SHA256
```

O nome do ficheiro começa por `ClinicoAssist`, o nome interno da aplicação. Mantém-se assim para que as versões novas continuem a usar os dados já guardados.

## Contacto

Para dúvidas, erros ou sugestões, abra uma [questão](../../issues) neste repositório.
