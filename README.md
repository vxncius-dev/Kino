# Kino

**Kino** é um cliente leve e otimizado do YouTube para Android, desenvolvido em 100% Jetpack Compose por [Vinícius Oliveira (@vxncius)](https://vxncius.com).

Este repositório hospeda as **Releases oficiais (APKs)**, o **manifesto de atualizações** consumido automaticamente pelo aplicativo e a documentação legal do projeto.

---

## Download

Baixe sempre a versão oficial mais recente na aba **[Releases](https://github.com/vxncius-dev/Kino/releases/latest)** ou pela página do projeto em **[vxncius.com/kino](https://vxncius.com/kino)**.

---

## Principais recursos

- Interface 100% Jetpack Compose otimizada para desempenho e baixo uso de memória.
- Player mobile adaptativo com Picture-in-Picture (PiP), capítulos, legendas, faixas de áudio originais e reprodução em segundo plano.
- Feed inicial, busca por texto e voz, Shorts com pré-carregamento, lista de **Mais Hypados** e suporte a vídeos colaboradores.
- **Downloads** privados dentro do próprio app com escolha de qualidade estilo YouTube Go.
- Integrações opcionais com **SponsorBlock**, **DeArrow** e **Return YouTube Dislike**.
- Sistema de atualização automática alimentado por [`manifest.json`](./manifest.json) com verificação de integridade SHA-256.

---

## Atualizações (`manifest.json`)

O aplicativo verifica automaticamente o arquivo público [`manifest.json`](./manifest.json) na branch `main`:

```text
https://raw.githubusercontent.com/vxncius-dev/Kino/main/manifest.json
```

Campos utilizados pelo atualizador do Kino:

| Campo | Descrição |
| --- | --- |
| `versionCode` | Código numérico da versão (comparado com `BuildConfig.VERSION_CODE`) |
| `versionName` | Nome legível da versão exibido na tela de atualização |
| `downloadUrl` | Link direto para o APK publicado em GitHub Releases |
| `sha256` | Hash SHA-256 do APK para validação de integridade antes da instalação |
| `apkSizeBytes` | Tamanho aproximado do APK em bytes |
| `releaseDate` | Data de lançamento (`YYYY-MM-DD`) |
| `subtitle` | Resumo curto exibido no topo da tela de atualização |
| `improvements` | Lista de melhorias exibida na tela de atualização |
| `fixes` | Lista de correções exibida na tela de atualização |
| `mandatory` | Define se a atualização é obrigatória (`true` / `false`) |

### Como publicar uma nova versão

1. Gere o APK de release (`assembleRelease`) e calcule o hash SHA-256 (`certutil -hashfile Kino.apk SHA256`).
2. Crie uma nova Release neste repositório com a tag (ex.: `v1.0.1`) e anexe o APK.
3. Atualize `versionCode`, `versionName`, `downloadUrl`, `sha256`, `apkSizeBytes`, `improvements` e `fixes` em [`manifest.json`](./manifest.json) e faça push para `main`.

---

## Documentação Legal

- [Licença de Uso](./LICENSE)
- [Licenças de Terceiros](./THIRD_PARTY_LICENSES.md)
- [Política de Privacidade](./PRIVACY.md)
- [Termos e Condições de Uso](./TERMS.md)

---

## Contato e Feedback

- Site: [vxncius.com/kino](https://vxncius.com/kino)
- E-mail: [vxncius@gmail.com](mailto:vxncius@gmail.com)

> **Aviso:** O Kino é um projeto independente e não possui afiliação, parceria ou endosso de Google LLC ou YouTube.
