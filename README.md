# André Michelon - Plugins

Plugins JSFX para REAPER da André Michelon Música.

| Plugin | Versão |
| --- | --- |
| [FFT OSC](https://andremichelon.com.br/plugins/fft-osc/) | 2.2.43 |
| [Monitor MIDI](https://andremichelon.com.br/plugins/monitor-midi/) | 3.4.68 |
| [Analisador de Acordes MIDI](https://andremichelon.com.br/plugins/analisador-de-acordes-midi/) | 1.4.31 |
| [Controlador MIDI](https://andremichelon.com.br/plugins/controlador-midi/) | 2.8.52 |

No REAPER, abra **Extensions → ReaPack → Import repositories…** e informe a URL do índice:

```text
https://raw.githubusercontent.com/AndreLJMichelon/PluginsREAPER/main/index.xml
```

Em **Browse packages**, instale **Ativar auxiliares Michelon** e os efeitos que deseja usar. Para o Monitor MIDI ou o Controlador MIDI, instale também **Editor de Superfície MIDI**. Execute a ação **Ativar auxiliares Michelon.lua** pela lista de ações e reinicie o REAPER. No Add FX, os efeitos aparecem em **Developers → André Michelon**.

Use **Synchronize packages** para receber atualizações. Se o pacote do FFT OSC trouxer uma revisão do perfil OSC, ela é aplicada ao reiniciar o REAPER ou ao repetir a ação de ativação. Se você personalizou o perfil, a ação preserva sua cópia e informa no console onde está a nova versão do pacote.

Instalação validada no Windows com REAPER 7.86 e ReaPack 1.2.6. Para os comandos de janela que dependem de js_ReaScriptAPI, instale a extensão no mesmo perfil.

Autoria e copyright de André L. J. Michelon. Consulte os avisos nos arquivos distribuídos.
