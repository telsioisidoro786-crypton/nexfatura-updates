# NexFatura — Repositório de Atualizações OTA (Over-The-Air)

[![NexFatura PDV v1.17.0](https://img.shields.io/badge/vers%C3%A3o-1.17.0-brightgreen?style=for-the-badge)](https://github.com/telsioisidoro786-crypton/nexfatura-updates/releases)
[![Status do OTA](https://img.shields.io/badge/status-ativo-success?style=for-the-badge)](https://github.com/telsioisidoro786-crypton/nexfatura-updates)
[![Assinatura Ed25519](https://img.shields.io/badge/assinatura-Ed25519-blue?style=for-the-badge)](https://github.com/telsioisidoro786-crypton/nexfatura-updates)
[![SHA-256 Verificado](https://img.shields.io/badge/integridade-SHA--256-blue?style=for-the-badge)](https://github.com/telsioisidoro786-crypton/nexfatura-updates)
[![PDV Offline](https://img.shields.io/badge/tipo-PDV%20Offline-green?style=for-the-badge)](https://github.com/telsioisidoro786-crypton/nexfatura-app)

Repositório oficial de distribuição de atualizações OTA (Over-The-Air) para o **NexFatura PDV** — Ponto de Venda Offline para Angola, desenvolvido em Cordova, totalmente offline-first e com blindagem de segurança de nível empresarial.

---

## 📦 Versão Atual

| Campo | Valor |
|-------|-------|
| **Versão** | `1.25.0` |
| **Código de versão** | `12500` |
| **Data de lançamento** | `27/11/2026` |
| **Tamanho do APK** | `15.95 MB` |
| **SHA-256** | `77de7831ac89f0ccc78765e4528b4ad849aef3fa1cf030125274c1b829889f04` |
| **Download** | [nexfatura-1.25.0.apk](https://telsioisidoro786-crypton.github.io/nexfatura-updates/apks/nexfatura-1.25.0.apk) |
| **Manifesto assinado** | [`update.json`](./update.json) |

---

## 🚀 Como funciona a atualização OTA

O aplicativo NexFatura PDV verifica automaticamente este repositório para novas versões. O fluxo é:

1. **Verificação** — O app acessa o `update.json` neste repositório a cada 24h (configurável).
2. **Validação de assinatura** — A assinatura Ed25519 do manifesto é verificada com a chave pública embutida no app.
3. **Comparação de versão** — Se `versionCode` no `update.json` for maior que a versão instalada, uma nova atualização está disponível.
4. **Download** — O APK é baixado da URL especificada no manifesto.
5. **Verificação de integridade** — O SHA-256 do APK baixado é comparado com o valor no `update.json`.
6. **Instalação** — O usuário é solicitado a instalar a nova versão.

> ⚠️ **Nota importante:** A versão 1.16.0 foi assinada com uma **nova keystore de release**. Usuários da versão anterior precisarão desinstalar o app antigo e instalar o novo APK manualmente (o Android não permite atualização de APK assinado com chave diferente).

---

## 🔒 Segurança

Este repositório adota múltiplas camadas de segurança para garantir a integridade e autenticidade das atualizações:

| Camada | Detalhe |
|--------|---------|
| **Assinatura digital** | O manifesto `update.json` é assinado com algoritmo **Ed25519** |
| **Verificação de hash** | SHA-256 do APK é incluído no manifesto e verificado pelo app antes da instalação |
| **Assinatura do APK** | O próprio APK é assinado com keystore de release (RSA-2048, SHA-256withRSA) |
| **Integridade do bundle** | O app verifica o hash do `app.bundle.js` contra `app.bundle.hash` no boot |
| **Verificação de certificado** | O app compara o SHA-256 do certificado de assinatura com um valor esperado embutido |
| **Anti-tamper** | Qualquer modificação no APK ou manifesto invalida a assinatura e bloqueia a atualização |

---

## 📁 Estrutura do Repositório

```
nexfatura-updates/
├── README.md                 # Este arquivo
├── update.json               # Manifesto OTA assinado (Ed25519)
└── apks/                     # Diretório de APKs publicados
    └── nexfatura-1.25.0.apk  # APK da versão 1.17.0 (atual)
```

---

## 📋 Changelog — Versão 1.25.0

- Ecrã dedicado de impressão de etiquetas.

---

## 📋 Changelog — Versão 1.24.0

- Lotes e validade, perfil contabilista, faturação recorrente e alertas de stock.

---

## 📋 Changelog — Versão 1.23.0

- Pagamentos por Multicaixa com referência no recibo.

---

## 📋 Changelog — Versão 1.22.0

- Pagamento misto (dois métodos na mesma venda).
- Área de Despesas com resumo mensal.

---

## 📋 Changelog — Versão 1.21.4

- Sessão mantida após atualizações.
- Notificações com identidade NexFatura.

---

## 📋 Changelog — Versão 1.21.0

- Fatura impressa em duas vias (cliente e empresa) com QR fiscal.
- Leitor USB mais estável no computador.

---

## 📋 Changelog — Versão 1.20.0

- Numeração coordenada entre telemóvel e computador, sem duplicados.
- Melhorias de desempenho da sincronização.

---

## 📋 Changelog — Versão 1.19.0

- Nova opção de sincronização de dados entre telemóvel e computador.
- Melhorias de desempenho e estabilidade.

---

## 📋 Changelog — Versão 1.18.0

- Melhorias gerais de desempenho e estabilidade da aplicação.
- Correção de pequenos problemas de funcionamento e navegação.
- Impressão de recibos mais fiável e recibos com informação mais completa.

---

## 📋 Changelog — Versão 1.17.1

- Correção de um problema que impedia a abertura da aplicação em alguns dispositivos.
- Melhoria geral de estabilidade ao iniciar o app.

---

## 📋 Changelog — Versão 1.17.0

- Correção de problemas de arranque e compatibilidade em alguns aparelhos.
- Melhoria de estabilidade e desempenho geral da aplicação.
- **Novo:** impressora térmica ESC/POS conecta e imprime (descoberta corrigida + API real do plugin BTPrinter).
- **Novo:** opção “Térmica (ESC/POS)” em Definições → Impressoras.
- **Novo:** recibo impresso com dados fiscais AGT (n.º do documento, NIF, IVA e hash).
- **Novo:** botão “Imprimir documento” na tela Documentos Fiscais (reimpressão de FT/NC/ND).
- **Novo:** QR Code e código de barras CODE128 na impressora térmica.

---

## 📋 Changelog — Versão 1.16.0

### 🛡️ Segurança
- Verificação de integridade do bundle ativada (hash separado em `app.bundle.hash`)
- Validação real da assinatura do APK (compara SHA-256 do certificado com valor esperado)
- `AndroidInsecureFileAccessEnabled` definido como `false`
- Keystore de release regenerado com senha forte
- `auditLog.details` criptografado em repouso (AES-GCM-256)
- Token JWT de sessão verificado em cada navegação (`App.navigate`)
- Timeout de sessão absoluto (8h) e inatividade (15 min)
- Rate limiting de login (lockout após 5 falhas, 15 min)

### ✨ Novos Recursos
- **Câmbio de moeda** via Frankfurter API (AOA → USD, EUR) com cache offline
- **Geocoding híbrido** (online via Nominatim + cache offline em IndexedDB)
- **Impressora térmica ESC/POS** via Bluetooth (plugin Cordova dedicado)
- **Leitor de código de barras** via Google ML Kit (mais rápido e preciso)

### 🐛 Correções
- `android:debuggable` removido do `AndroidManifest.xml` (lint release)
- Senhas do `build.json` e `release-signing.properties` atualizadas

---

## 🛠️ Como publicar uma nova versão OTA

### Pré-requisitos

- Chave privada Ed25519 (`private-key.pkcs8.b64`) — **nunca commitar no repositório**
- Chave pública correspondente embutida no app (`app.js` → `otaPublicKey`)
- Keystore de assinatura do APK (`.keystore`)

### Passos

1. **Gerar o APK release** no repositório `nexfatura-app`:
   ```bash
   cordova build android --release -- --packageType=apk
   ```

2. **Copiar o APK** para este repositório:
   ```bash
   cp nexfatura-app/platforms/android/app/build/outputs/apk/release/app-release.apk \
      nexfatura-updates/apks/nexfatura-X.Y.Z.apk
   ```

3. **Calcular o SHA-256 do APK**:
   ```bash
   sha256sum nexfatura-updates/apks/nexfatura-X.Y.Z.apk
   ```

4. **Atualizar o `update.json`** com:
   - `version` e `versionCode` incrementados
   - Novo `sha256` e `fileSize`
   - Novo `releaseDate`
   - Changelog detalhado

5. **Assinar o manifesto**:
   ```bash
   node nexfatura-app/scripts/sign-update.mjs \
       nexfatura-updates/update.json \
       private-key.pkcs8.b64 \
       nexfatura-updates/update.json
   ```

6. **Commit e push**:
   ```bash
   git add apks/nexfatura-X.Y.Z.apk update.json
   git commit -m "release: OTA vX.Y.Z - descrição das mudanças"
   git push origin main
   ```

---

## 🌐 URLs Úteis

| Recurso | URL |
|---------|-----|
| Manifesto OTA | `https://telsioisidoro786-crypton.github.io/nexfatura-updates/update.json` |
| Último APK | `https://telsioisidoro786-crypton.github.io/nexfatura-updates/apks/nexfatura-1.25.0.apk` |
| Repositório do App | `https://github.com/telsioisidoro786-crypton/nexfatura-app` |
| Releases do App | `https://github.com/telsioisidoro786-crypton/nexfatura-app/releases` |

---

## 📄 Licença

Este repositório contém apenas artefatos de distribuição (APKs e manifestos de atualização). O código-fonte do aplicativo NexFatura PDV está disponível no repositório [`nexfatura-app`](https://github.com/telsioisidoro786-crypton/nexfatura-app).

---

<div align="center">
  <strong>NexFatura PDV — Ponto de Venda Offline para Angola</strong><br>
  Desenvolvido com foco em segurança, privacidade (LGPD/GDPR) e operação 100% offline
</div>
