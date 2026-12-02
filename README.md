# Filtro de retenções

Página que separa, de um lote de XMLs de NFS-e baixado da Jettax, as notas de **serviços tomados com retenção federal** (PIS/COFINS/CSLL, IRRF e INSS), confere os valores e prepara os arquivos para importar na Domínio.

## Como usar

1. Baixe na Jettax o .zip com os XMLs do mês (pode ter vários clientes).
2. Abra a página no Chrome ou no Edge e arraste o .zip.
3. Clique em **Salvar na pasta** (grava `pasta/AAAA-MM/CLIENTE/*.xml` e a planilha de conferência) ou baixe o .zip e a planilha.
4. Confira a planilha e importe os XMLs na Domínio.

## O que é conferido

- PIS/COFINS/CSLL retido contra a alíquota do código `tpRetPisCofins` (NT SE/CGNFS-e 007/2026), com a divisão 0,65% / 3% / 1%.
- IRRF contra 1,5% ou 1%; INSS contra 11% ou 3,5%.
- Retenção de prestador do Simples Nacional/MEI, retenções de até R$ 10,00 e fechamento do total retido.
- Notas tomadas sem retenção de prestador não optante acima do limite de dispensa (para conferência).

Lê NFS-e no Padrão Nacional.

## Privacidade

Os arquivos são lidos **somente no navegador** de quem usa. Nenhuma nota é enviada para servidor algum.
**Nunca** coloque XMLs, planilhas ou dados de clientes neste repositório.
