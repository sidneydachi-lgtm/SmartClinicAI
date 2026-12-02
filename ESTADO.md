# Estado do projeto: Smart ClinicAI

> Arquivo de retomada. Numa conversa nova com o Claude, diga "continua o SmartClinicAI" e peça para ler este arquivo primeiro. Atualizar ao fim de cada sessão de trabalho.

**Última atualização:** 02/12/2026, versão **v2.2**

## O que é
Censo hospitalar e apoio à decisão clínica para a enfermaria (residentes e staffs/hospitalistas). Subtítulo: "CENSO HOSPITALAR & DECISÃO CLÍNICA". Começou como o app "Amigo Residente", feito no Base44, e foi reconstruído com o Claude.

- **App:** https://sidneydachi-lgtm.github.io/SmartClinicAI/
- **Formato:** PWA de um arquivo só (`index.html`), instalável no celular e funciona offline.

## O que já está pronto
- Censo com filtros e alertas. O leito tem 3 estados: cinza (não evoluído), amarelo (em andamento) e verde (evoluído). Pendências ficam em destaque.
- Ficha do paciente: identificação, status basal (ECOG/PPS/CFS), sinais vitais, alergias, exames laboratoriais (calculadora de gasometria), prescrição, antibióticos (contador de dias) e medicamentos contínuos.
- Importar prescrição por foto ou texto.
- Passagem de plantão geral (SBAR).
- Escores e calculadoras por especialidade, com busca, incluindo a aba Nefro (KDIGO, CKD-EPI 2021, Cockcroft-Gault).
- Base de medicamentos com ajuste renal dentro do próprio app.
- Botão "Perguntar ao Claude", que leva a dúvida para o app do Claude. Ler foto funciona sem chave; chave do Gemini é opcional.
- PIN e biometria (WebAuthn), termos de uso, backup manual (exportar/importar), tema e tamanho de fonte.
- Lixeira de pacientes: a exclusão pode ser desfeita por 14 dias e depois é apagada de vez.

## Decisões tomadas
- Nome do paciente: primeiro nome e só as iniciais do restante (ex.: Maria A.S.).
- Dados só no aparelho. Sem backup automático no Google Drive por enquanto; backup manual.
- Um repositório por app, sem misturar com os outros.
- Visual sóbrio. Custo de IA mínimo (SBAR e transcrição de fotos).

## Ideias em aberto
- Juntar SmartClinicAI, NefroClinic e EmergêncIA num app só, com tela inicial para escolher (um ícone no celular).
- Possível comercialização no futuro (cuidados de LGPD).

## Como funciona o código
- `index.html`: o app inteiro.
- `sw.js`: offline com rede primeiro. Basta trocar o `index.html` para publicar uma versão nova.
- `manifest.webmanifest` e os ícones: instalação no celular.
