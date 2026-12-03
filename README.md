# NEXUS REBOOT X — ANDROID POCKET MINI (código-fonte)

Launcher gamer cyberpunk (roxo/azul/ciano/magenta). App novo: pacote `com.nexus.rebootx`
(instala ao lado do tvhome modificado; nenhum código do tvhome foi reaproveitado).

## STATUS HONESTO
- Escrito sem Android SDK, Gradle nem aparelho neste ambiente. **NÃO foi compilado nem testado.**
  Só passou por checagem de sintaxe do Java; podem existir erros de compilação para você me mandar.
- Sem testes automatizados, sem medição de desempenho, sem teste de launcher padrão em aparelho.

## Como compilar
1. Android Studio (Koala+) > Open > esta pasta > Build > Build APK(s). Ou, com Gradle 8.7 e JDK 17:
   `gradle wrapper && ./gradlew assembleDebug` -> `app/build/outputs/apk/debug/`.
2. Sem dependências externas (só APIs do Android). minSdk 21, targetSdk 34.
3. Assine/zipalign como você já faz com o outro app, se usar o APK de release.

## Instalar como launcher
Abra o app > CONFIG > "TROCAR LAUNCHER PADRÃO" (abre os ajustes do Android) e escolha NEXUS REBOOT X.
Para voltar ao normal: a mesma tela, escolhendo o launcher original. Dentro do app,
"INTERFACE: GAMER/SIMPLES" liga/desliga todos os efeitos.

## Mapa módulo -> arquivo
| Módulo | Arquivo | Estado |
|---|---|---|
| HOME/SHELL/GAMING HUB/SETTINGS | `MainActivity.java` | grade, busca, favoritos, recentes, ocultar, jogos (auto + manual), 4 abas, abrir apps por intent, reação a instalar/remover app |
| VOXEL (gráficos) | `BgView.java` | céu, sol retrô, skyline em blocos, grade em perspectiva, partículas, vinheta, paralaxe por acelerômetro, redução automática de efeitos |
| THEMES + STORAGE | `Prefs.java` | 6 perfis com 6 parâmetros reais, persistência, exportar/importar (validado), restaurar |
| SYSTEM MONITOR | `SystemMonitor.java` | FPS/ms do renderizador, heap, PSS, RAM do sistema, bateria, temp. da bateria, rede, aparelho; "indisponível" quando o Android não informa |
| Manifesto | `AndroidManifest.xml` | LAUNCHER + HOME, `<queries>` só para apps de launcher (sem QUERY_ALL_PACKAGES), única permissão: ACCESS_NETWORK_STATE |

## Parcial / pendente (não implementado)
- WallpaperService animado, shaders OpenGL ES/GLSL (hoje tudo é Canvas), widgets, sons de interface
- Tema por jogo, ícones 3D por app, coleções personalizadas, reordenar ícones por arrastar
- Navegação por controle Bluetooth: só o foco padrão do Android (D-pad/teclado) na grade; sem mapeamento próprio
- Importar/exportar por arquivo (hoje via área de transferência)
- Modo horizontal: adapta colunas; não há layout próprio de console

## Limites do Android (não é falha do app)
Launcher comum não altera shaders de outros apps, não faz overclock, não lê CPU/ping de forma confiável.
O monitor mostra só o que o Android entrega e não inventa números.

## Componentes do tvhome original
Descartados: todos (UI, classes, ícones, serviço de acessibilidade). Só a ideia de filtro HOME foi mantida.
