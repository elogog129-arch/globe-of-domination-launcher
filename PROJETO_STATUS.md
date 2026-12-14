# PROJETO_STATUS.md — GODstein - Modular Launcher Studio

**Curador / Idealizador:** `@ferzferax` ([GitHub](https://github.com/ferzferax))  
**Pacote Base (Esqueleto):** `com.ferzferaz.godstein` (`GODstein Launcher`)  
**Repositório Público:** [ferzferax/GODstein-Modular-Launcher](https://github.com/ferzferax/GODstein-Modular-Launcher)  
**Última atualização:** 2026-11-22

---

## Globe-OF Domination (Fork) — Registro de Trabalho

**Fork:** `elogog129-arch/globe-of-domination-launcher`  
**Pacote do app do fork:** `com.globeofdomination.launcher`  
**Label:** `Globe-OF Domination`  
**Versão:** `1.1.0-globe-of-domination`

### Concluído no fork

- [x] Identidade própria do app: pacote renomeado de `com.ferzferaz.godstein` para `com.globeofdomination.launcher` (manifest, fontes, catálogo do Acervo e Studio), permitindo instalação lado a lado com o GODstein original.
- [x] Registro HOME completo: `MAIN` + `HOME` + `DEFAULT` + `LAUNCHER` no `AndroidManifest.xml`, com `singleTask`, `clearTaskOnLaunch` e `stateNotNeeded` (comportamento correto de launcher ao pressionar Home e após o sistema encerrar o processo).
- [x] Prompt de launcher padrão no primeiro uso + botão **Definir como Launcher Padrão** no painel `⚡ Globe` (abre `Settings.ACTION_HOME_SETTINGS`).
- [x] Acesso nativo ao papel de parede: botão **Alterar Papel de Parede** no painel `⚡ Globe` (`ACTION_CHANGE_WALLPAPER` no Android 8.1+, fallback `ACTION_WALLPAPER_SETTINGS`).
- [x] Persistência de todas as configurações (toggles do painel, dock fixado, prompt já exibido) via `SharedPreferences` (`globe_prefs`), sobrevivendo a morte do processo e reinício do aparelho.
- [x] `onNewIntent` fecha a gaveta ao voltar para a Home; receiver de instalação/remoção de apps registrado como `RECEIVER_NOT_EXPORTED`.
- [x] Studio (`godstein_studio.py`) parametrizado pelo `skeleton_package` do catálogo, gerando `dist/Globe_OF_Domination.apk` e bundle Morphe compatível com o novo pacote.
- [x] Toda a funcionalidade original do GODstein preservada: Esfera Holo 3D, Dock limpo, Gaveta com teclado automático e Auto-Launch, créditos open-source e zero telemetria.

### Pendente no fork

- [ ] Recompilar o APK do fork (`python godstein_studio.py --build`) — requer JDK 17 + Android SDK 36 + `uber-apk-signer` (o APK antigo `dist/GODstein_Launcher.apk` foi removido por se referir ao pacote anterior).
- [ ] Testes em hardware real (seleção como padrão, botão Home, reinício do aparelho, recuperação de processo).
- [ ] Widgets via `AppWidgetHost` e integração adicional com gestos (próximas etapas do roadmap).

---

## Status Atual

- [x] Estrutura do estúdio criada em `GODstein - Modular Launcher Studio`
- [x] Motor **Destrinchador de APKs** (`destrinchador/apk_analyzer.py`) implementado e testado em todos os 10 APKs de `Desktop\APKs`
- [x] Catálogo modular do **Acervo** (`acervo/patches_catalog.json`) populado com módulos e créditos GitHub
- [x] **APK Esqueleto Modular (`skeleton/`)** compilado nativamente contra Android SDK 36 (`aapt2` + `javac` + `d8` + `uber-apk-signer`)
- [x] Exportador de bundle compatível com **Morphe** (`morphe_bundle/godstein-morphe-patches.json`)
- [x] **GODstein_Launcher.apk** instalado e validado no Samsung Galaxy S23 FE (`SM-S711B` / Android 16)
- [x] Patch seguro do DNA Launcher (`dna-holo-safe-patch` via `setAlpha(0f)` + `setTranslationY(500f)`) preparado sem crash de blur 0x0

---

## Funcionalidades Incluídas no GODstein (`com.ferzferaz.godstein`)

1. **Esfera Holo 3D Fibonacci (`HoloSphereView.java`):** Rotação 360° com física de inércia suave, giro automático opcional e **zero barra de pesquisa fixa na tela inicial**.
2. **Dock Limpo Inferior:** Apenas atalhos favoritos (personalizáveis com toque longo) + botão da gaveta.
3. **Gaveta com Teclado Automático & Auto-Launch:** Abre o teclado virtual imediatamente ao entrar na gaveta e lança o aplicativo automaticamente quando resta 1 correspondência ao digitar.
4. **Painel de Créditos & Módulos (`⚡ GODstein`):** Exibe `@ferzferax` e links clicáveis para os repositórios GitHub originais dos projetos aproveitados (AuraOrbit, Arcanum, Beam, Bluke, NotiFilter, BlockAds, Dragon/Grace/Mink Concepts).
5. **Zero Telemetria & Zero Rede:** Apenas `QUERY_ALL_PACKAGES` no manifesto.

---

## Publicação no GitHub

- Repositório Público: https://github.com/ferzferax/GODstein-Modular-Launcher
- Release `v1.0.0`: `GODstein_Launcher.apk` + `godstein-morphe-patches.json`

---

## Próximos Passos Planejados

- Analisar novos APKs (Dragon Launcher, Grace, Mink, etc.) usando `python godstein_studio.py --analyze <caminho.apk>` ou o atalho `GODstein_Studio.bat` na Área de Trabalho.
- Expandir os módulos de integração no `skeleton/` conforme novas funcionalidades forem extraídas para o acervo.
