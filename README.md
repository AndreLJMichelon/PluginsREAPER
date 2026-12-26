# André Michelon - Plugins

Plugins JSFX para REAPER da André Michelon Música.

| Plugin | Versão |
| --- | --- |
| FFT OSC | 2.2.42 |
| Monitor MIDI | 3.4.67 |
| Analisador de Acordes MIDI | 1.4.30 |
| Controlador MIDI | 2.8.51 |

No REAPER, abra **Extensions → ReaPack → Import repositories…** e informe a URL do índice:

```text
https://raw.githubusercontent.com/AndreLJMichelon/PluginsREAPER/main/index.xml
```

Em **Browse packages**, instale **Ativar auxiliares Michelon** e os efeitos que deseja usar. Para o Monitor MIDI ou o Controlador MIDI, instale também **Michelon MIDI (biblioteca compartilhada)**. Execute a ação **Ativar auxiliares Michelon.lua** pela lista de ações e reinicie o REAPER. Procure os efeitos no Add FX pelo sufixo **(André Michelon)**.

Use **Synchronize packages** para receber atualizações. Se você já tem o Monitor MIDI, selecione a biblioteca compartilhada em **Browse packages** junto com as atualizações do Monitor e da ação de ativação. O pacote do Monitor passa a 3.4.67.1. O JSFX continua em 3.4.67. Se o pacote do FFT OSC trouxer uma revisão do perfil OSC, ela é aplicada ao reiniciar o REAPER ou ao repetir a ação de ativação. Se você personalizou o perfil, a ação preserva sua cópia e informa no console onde está a nova versão do pacote.

Instalação validada no Windows com REAPER 7.86 e ReaPack 1.2.6. Para os comandos de janela que dependem de js_ReaScriptAPI, instale a extensão no mesmo perfil.

Autoria e copyright de André L. J. Michelon. Consulte os avisos nos arquivos distribuídos.
