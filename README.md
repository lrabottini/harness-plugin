# Harness (plugin do Claude Code)

Skills e subagentes do harness.

Instalação do plugin (Claude Code 2.1.275 ou superior):

    /plugin install harness --marketplace lrabottini/harness-plugin

Para o guard (hooks), registre uma vez por máquina, em qualquer sistema operacional:

    python instalar-hooks.py --escopo usuario
    python doctor.py

O instalador usa o Python que o executa, registra o guard em forma exec (sem shell) com onFailure=block e o copia para
~/.claude/harness/ (caminho estável). Exige Claude Code 2.1.295 ou superior. Veja docs/instalacao.md no repositório da fonte.
