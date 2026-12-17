# 06. Arquitetura técnica em GameMaker

## Organização prevista

O projeto será desenvolvido em GameMaker Language (GML). A pasta proposta para o projeto é `jogo/`, com o ficheiro `DezMilDias.yyp`. O editor gere os recursos e os respetivos ficheiros `.yy`. Os originais gráficos mantêm-se em `assets/` na raiz do repositório.

| Recurso em jogo/ | Função |
| --- | --- |
| `rooms/` | `rm_village` para exploração e `rm_duel_arima` e `rm_duel_akiyama` para os duelos |
| `objects/` | Jogador, adversários, NPCs, interface e gestores |
| `sprites/` | Animações importadas com origem alinhada pelos pés |
| `scripts/` | Funções GML partilhadas para combate, diálogos e progresso |
| `sequences/` | Apresentação dos adversários e momentos narrativos |
| `datafiles/` | Ficheiros incluídos no jogo, como `dialogos.json` e `codex.json` |

## Objetos e eventos

O diagrama de classes usa nomes lógicos. **Entity** corresponde a `obj_entity`, objeto-pai que inicializa a vida e a velocidade no evento Create. **PlayerMusashi** e **EnemyFighter** herdam esses dados. Quando um filho redefine o evento Create, chama `event_inherited()` antes de definir os seus próprios valores.

- **Create** inicializa o estado, os temporizadores e a orientação.
- **Step** lê comandos ou decisões da IA, atualiza o movimento e resolve o combate. Um único estado controla cada lutador, impedindo ataques durante a recuperação.
- **Animation End** termina ações de duração limitada, como um corte. A morte permanece no último frame.
- **Draw GUI** apresenta a vida, o diálogo, as notificações do códex e a transição entre rooms.

## Regresso à aldeia

O GameManager (`obj_game_manager`) e o CodexManager (`obj_codex_manager`) têm uma única instância persistente cada. São criados uma vez no arranque. Musashi e o adversário pertencem à respetiva room. O gestor guarda a posição de regresso antes de iniciar o duelo.

Exemplo em GML para o evento Create do gestor do jogo e o método chamado quando termina o efeito de transição.

```gml
persistent = true;
regresso = undefined;

iniciar_duelo = function(_jogador, _arena) {
    regresso = { origem: room, px: _jogador.x, py: _jogador.y };
    room_goto(_arena);
};
```

Depois da vitória, o gestor desbloqueia a entrada do códex e chama `room_goto(regresso.origem)`. No evento Room Start, se a room corresponder à origem guardada, repõe as coordenadas do jogador e limpa `regresso`. Em caso de derrota, reinicia a arena sem atribuir a recompensa.

## Colisões e defesa

A máscara corporal do lutador define a zona vulnerável. A zona da lâmina só fica ativa nas subimagens de impacto, identificadas por `floor(image_index)`. Uma verificação com `collision_rectangle` testa a área à frente do atacante. Cada golpe regista quem já atingiu para evitar dano repetido.

A defesa frontal é verificada antes do dano. Se o jogador iniciou a guarda há 0,15 segundos ou menos, o atacante fica desequilibrado. Fora dessa janela aplica-se o bloqueio normal. O tempo decorrido pode ser acumulado em segundos com `delta_time / 1000000`.

## Dados e gravação

O gestor de diálogos e o códex leem os respetivos ficheiros incluídos com `json_parse`. O progresso é gravado separadamente em `progresso.json` com `json_stringify`. Guardam-se os identificadores das entradas desbloqueadas, as missões, a posição e o nome da room. Ao carregar, validam-se os dados antes de restaurar o estado.
