# rsync-unity

Assistente interativo (TUI com `dialog`) para configurar sincronizações periódicas com `rsync` no Linux, usando `systemd --user` (timer + service) e notificações de desktop opcionais.

O script foi pensado para uso no Debian 13, mas pode funcionar em outras distribuições Linux com sessão de usuário `systemd`, `bash`, `rsync` e `dialog`. As notificações são opcionais e usam o backend disponível no ambiente (não dependem só do GNOME).

## O que o programa faz

- Cria um script de sincronização personalizado em `~/.local/bin/rsync-gnome-sync.sh`.
- Cria e ativa automaticamente:
  - serviço: `~/.config/systemd/user/rsync-gnome-sync.service`
  - timer: `~/.config/systemd/user/rsync-gnome-sync.timer`
- Executa a sincronização no intervalo definido (em segundos).
- Pode mostrar notificações no desktop ao concluir, avisar ou falhar (opcional).
- Registra logs em `~/.local/share/rsync-gnome-sync.log`.
- Permite reconfigurar, testar, pausar/retomar e remover a automação pelo menu.

## Requisitos

- Linux com `systemd` (sessão de usuário disponível via `systemctl --user`).
- Bash.
- Pacotes/ferramentas obrigatórias:
  - `dialog` (interface no terminal)
  - `rsync` (sincronização)
- Opcional (para notificações): `notify-send`/`libnotify-bin`, `gdbus`, `kdialog` ou `zenity` (o script detecta automaticamente).

Na primeira execução, o script tenta instalar automaticamente `dialog` e `rsync` com `apt-get` (pede `sudo` apenas para essa etapa). Também tenta instalar `libnotify-bin` quando possível; notificações são opcionais.

## Como usar

1. Dê permissão de execução (se necessário):

   ```bash
   chmod +x ./rsync-unity
   ```

2. Execute como usuário normal (não use `sudo`):

   ```bash
   ./rsync-unity
   ```

3. Use o menu principal para configurar ou gerenciar o backup.

> Importante: não execute com `sudo`. O script cria o timer/serviço no `systemd` do usuário atual. Se rodar como root, a automação será criada para o usuário root.

## Menu principal

Ao abrir o programa, você verá estas opções:

1. **Criar ou reconfigurar backup (origem, itens e destino)**
   - Abre o assistente de configuração.
   - Gera/atualiza o script de sincronização e reinstala/reinicia o timer.

2. **Ver status atual e últimas linhas do log**
   - Mostra se o timer está ativo/pausado.
   - Mostra próxima execução agendada.
   - Mostra a configuração atual (origem, destino, modo, compatibilidade, notificações, metadados, exclusões, intervalo e itens).
   - Mostra as últimas linhas do log.

3. **Executar sincronização agora (teste imediato)**
   - Dispara o serviço manualmente (`systemctl --user start rsync-gnome-sync.service`).
   - Útil para validar a configuração sem esperar o timer.

4. **Pausar ou retomar o timer automático**
   - Se estiver ativo: desabilita e pausa o timer.
   - Se estiver pausado/inexistente ativo: reabilita e inicia o timer.

5. **Remover serviço, timer e script**
   - Para e remove timer/serviço.
   - Remove o script gerado.
   - Não apaga os arquivos já sincronizados no destino.

0. **Sair**
   - Fecha o programa.

## Assistente de configuração (passo a passo)

> Dica: para aplicar mudanças em uma configuração já existente (novas opções/correções), reexecute o assistente pela opção **1** do menu.

### 1/10 - Diretório de origem
- Navegador interativo de pastas.
- Você pode entrar em pastas, subir (`..`) ou digitar o caminho manualmente.
- A origem selecionada é a base da sincronização.

### 2/10 - Modo de listagem (pastas)
- Escolha como a lista de pastas da origem será exibida:
  - **Somente nível atual (recomendado)**: mostra apenas as pastas do primeiro nível (lista mais simples e menos confusa).
  - **Recursivo**: inclui subpastas em profundidade.
- O padrão é **Somente nível atual**. Se a configuração anterior já tiver subpastas aninhadas selecionadas, o modo recursivo é pré-selecionado.

### 3/10 - Seleção de pastas e arquivos
- Lista as pastas conforme o modo escolhido no passo anterior e os arquivos visíveis (nível 1) da origem.
- Use `ESPAÇO` para marcar/desmarcar e `ENTER` para confirmar.
- Opção `[TODOS]/`: sincroniza todo o conteúdo visível da origem.
- Arquivos/pastas ocultos (nomes iniciados com `.`) não são exibidos para seleção e são excluídos da sincronização.

### 4/10 - Modo de sincronização
- **Espelho (`mirror`)**: o destino fica igual ao que foi marcado na origem.
  - Arquivos/pastas no destino que não estiverem na seleção podem ser apagados.
  - Também remove do destino itens cobertos por exclusões (`--delete-excluded`).
- **Aditivo**: apenas copia/atualiza.
  - Não apaga arquivos extras que já existam no destino.
  - Itens selecionados em subpastas preservam o caminho relativo no destino (ex.: selecionar `pai/filho` copia para `DESTINO/pai/filho`).

### 5/10 - Compatibilidade com Windows (NTFS/FAT/exFAT)
- **Sim**: modo recomendado para discos/partições Windows (NTFS, FAT32, exFAT), pendrives ou compartilhamentos montados com semântica Windows.
  - Usa opções mais seguras para esses sistemas de arquivos (sem preservar permissões/donos/grupo POSIX, tolerância de horário, tratamento seguro de links).
  - Reduz erros comuns como falha ao aplicar permissões, donos, symlinks ou atributos não suportados.
  - Links simbólicos podem não ser preservados como symlinks nesse modo (compatibilidade/praticidade em FS Windows).
- **Não**: mantém o comportamento padrão Linux (`rsync -a`).

Observação: o script tenta detectar origem/destino em FS Windows e mostra aviso no resumo se a compatibilidade estiver desligada.

### 6/10 - Preservação de metadados
- **Sim**: preserva metadados extras (`-A -X -H -S`: ACLs, xattrs, hardlinks e arquivos esparsos).
- **Não**: preserva apenas o básico.
  - No Linux padrão: `-a`.
  - No modo compatibilidade Windows: modo básico seguro (sem perms/donos/grupo/symlinks).

### 7/10 - Exclusões adicionais
- Permite informar padrões extras de exclusão separados por espaço.
- Exemplos: `node_modules *.tmp *.iso`
- No modo espelho, itens excluídos também podem ser removidos do destino (para manter o espelho coerente).

### 8/10 - Intervalo
- Define o intervalo entre sincronizações em segundos.
- Valor aceito: inteiro entre `10` e `86400`.

### 9/10 - Notificações
- Permite escolher se o script vai ou não mostrar notificações de desktop.
- **Sim**: envia avisos de sucesso/aviso/erro.
- **Não**: não envia notificações (o resultado continua no log).

### 10/10 - Diretório de destino
- Navegador interativo de pastas (permite criar nova pasta).
- O destino recebe os arquivos sincronizados.

## Confirmação e prévia (modo espelho)

Antes de salvar, o programa mostra um resumo da configuração. No modo **espelho**, ele executa uma prévia (`rsync --dry-run --itemize-changes --delete`) com a mesma seleção e mostra:

- Quantos itens seriam apagados do destino.
- Exemplos dos itens que seriam apagados.

Se nada for apagado, informa que a prévia não encontrou exclusões no destino.

No modo espelho, a confirmação padrão vem marcada como "Não" para evitar ativação acidental.

## Segurança e validações

O script inclui proteções para reduzir risco de sincronização destrutiva:

- Não permite usar `/` como origem ou destino.
- Não permite origem e destino iguais.
- Não permite origem dentro do destino nem destino dentro da origem.
- Salva o UUID do sistema de arquivos do destino (quando disponível) e cancela a execução se o destino não estiver montado na unidade esperada.
- Se algum item marcado não existir na origem, a sincronização é cancelada (proteção contra origem/montagem incorreta), tanto no modo espelho quanto no aditivo.
- No modo espelho com "TODOS": cancela se a origem estiver vazia (sem itens visíveis) e o destino não estiver vazio (proteção contra origem desmontada).
- Arquivos ocultos (`.*`) são excluídos por padrão.
- O log é rotacionado automaticamente quando passa de ~2 MB (mantém as últimas 5000 linhas).

## Arquivos gerados e usados

- Script de sincronização: `~/.local/bin/rsync-gnome-sync.sh`
- Service do usuário: `~/.config/systemd/user/rsync-gnome-sync.service`
- Timer do usuário: `~/.config/systemd/user/rsync-gnome-sync.timer`
- Log: `~/.local/share/rsync-gnome-sync.log`
- Marcador de primeira execução: `~/.local/state/rsync-gnome-sync/first-run.done`

## Notificações e logs

- As notificações são opcionais (podem ser desativadas no assistente).
- Quando ativadas, o script tenta usar automaticamente o backend disponível:
  - `notify-send` (libnotify; GNOME/KDE/XFCE/etc.)
  - `gdbus` (DBus `org.freedesktop.Notifications`)
  - `kdialog` (KDE)
  - `zenity` (fallback)
- Eventos notificados (quando ativado): itens sincronizados, aviso (ex.: código 24 do rsync) e erros.
- O log registra cada execução com data/hora e código de retorno do `rsync`.
- Código `24` do `rsync` (arquivos alterados durante a cópia) é tratado como aviso, não como falha grave.

## Comandos úteis (manual)

Ver status do timer:

```bash
systemctl --user status rsync-gnome-sync.timer
```

Listar próxima execução:

```bash
systemctl --user list-timers rsync-gnome-sync.timer
```

Executar agora:

```bash
systemctl --user start rsync-gnome-sync.service
```

Ver logs do systemd do serviço:

```bash
journalctl --user -u rsync-gnome-sync.service -n 50 --no-pager
```

Ver log do script:

```bash
tail -n 50 ~/.local/share/rsync-gnome-sync.log
```

## Limitações e observações

- O assistente seleciona pastas até 2 níveis e arquivos apenas no nível 1 da origem (para manter a navegação simples). Você pode usar a opção `[TODOS]/` para incluir toda a árvore visível.
- A sincronização ignora arquivos ocultos (`.*`) por padrão.
- O modo espelho pode apagar dados no destino; revise a prévia com atenção.
- A prévia do modo espelho pode demorar em árvores grandes (ela executa um `rsync --dry-run`).
- Para destinos Windows (NTFS/FAT/exFAT), prefira ativar a compatibilidade Windows para evitar erros de metadados/permissões.
- No modo compatibilidade Windows, symlinks/metadados POSIX podem não ser preservados como no Linux.
- O script foi projetado para sessões de usuário com `systemd`; em ambientes sem `systemctl --user` ele não funcionará.
- As notificações dependem de uma sessão gráfica/DBus de usuário disponível no momento da execução.
- O agendamento usa timer do `systemd` (não `cron`).

## Estrutura do projeto

- `rsync-unity`: script principal (assistente + geração do script de sync + instalação do timer/serviço)
- `README.md`: este guia
