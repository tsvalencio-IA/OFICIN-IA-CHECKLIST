# OFICIN-IA CHECKLIST — repositório separado

Sistema separado do SaaS principal, mas integrado ao mesmo Firebase/banco do OFICIN-IA.

## Arquivos principais

- `checklist.html`: aplicativo web/PWA do checklist.
- `js/checklist.js`: login, histórico por placa, checklist técnico, entrega/conferência, PDF/XLSX/JSON, edição/exclusão por gestor.
- `data/checklist-model.json`: modelo técnico padrão concessionária.
- `manifest.webmanifest`: PWA separado para o novo domínio.
- `service-worker.js`: cache isolado do checklist.
- `.github/workflows/build-apk.yml`: gera APK Android próprio.
- `capacitor.config.json`: appId Android separado: `br.com.thiaguinhosolucoes.checklistsolo`.

## Como subir

1. Crie um repositório novo, por exemplo `OFICIN-IA-CHECKLIST`.
2. Envie todos os arquivos deste ZIP para esse novo repositório.
3. Publique na Vercel/GitHub Pages com domínio próprio, exemplo `oficin-ia-checklist.vercel.app`.
4. No GitHub, vá em **Actions > Build Checklist APK > Run workflow** para gerar o APK.

## Integração com o SaaS

Usa o mesmo Firebase oficial do SaaS:

- `oficinas`
- `funcionarios`
- `ordens_servico`
- `checklists`
- `checklistsEntrega`

Não usa acesso anônimo na interface. O usuário precisa entrar com usuário/senha da oficina/funcionário do SaaS.

## Correção de modelagem

Retífica, regulagem, lubrificação, limpeza, ajuste e revisão agora são **ações do item**, não itens duplicados.

Exemplo:

- Item: `Disco de freio dianteiro`
- Ações: `OK`, `Atenção`, `Trocar`, `Retificar`, `Regular`, `N/A`

## App separado

O appId é diferente do SaaS principal. Isso permite instalar o checklist como APK/ícone separado.
