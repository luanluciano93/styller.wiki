## Versão 2022
* Ajustado chests de quests.
* Ajustado extra exp para jogadores premium.
* Ajustado script database-clean.
* Adicionado tabuleiro de xadrez e script para limpa-lo.
* Fixado erro de mensagem ao abrir o death channel.
* Retirado monstros de versões mais atualizadas.
* Mudança de arquivo do maxItemsPerTile e add no configCustom.
* Adicionado um "buraco" de entrada na cave de GS (estava sem).
* Adicionado script para limitar total de itens por tile.
* Arrumado NPC Riona que estava com dois parâmetros de shop_buyable.
* Ajustado script do bank.lua
* Adicionado alguns jungle grass no mapa.
* Adicionado alguns fragile ices no mapa.
* Deletado o revscript /pos (conflito).
* Atualizado o event onTargetCombat.
* Adicionado raid de Giant Spider Wyda.
* Adicionado ao NPC Obi para vender empty goldfish bowl.
* Respawn Ushuriel com no logout.
* Fixado erro nas alavancas.
* Fixado erro da recompensa da inquisition quest.
* Reescrito alguns arquivos com ajuste de necessidade de slot e capacidade para adquirir recompensas.
* Ajustado novo ID do event token.
* Adicionado checagem de house na cidade premium para jogador não premium.
* Adicionado premium scroll (ID 8694).
* Trocado ID do event coin de 9020 para 12411.
* Ajustado loot do Pirate Skeleton que estava dando special coin.
* Criado script para verificar sistema de trainer e adicionado no mapa em todos os tiles das salas de trainer.
* Fixado os scripts aol e znote_shop que estavam errados após a última atualização.
* Fixado diferença de attackspeed de Sorcerer.
* Fixado spell "exevo flam hur"
* Reconstruído script customConfig
* Ajustado diversos scripts colocando as variáveis e funções locais para dentro da função principal.
* Mudança em alguns scripts da função removeMoney para removeTotalMoney.
* Reajustado a função de exhaustion principal e reajuste dela em vários scripts.
* Update no script bank.lua em NPCS.
* Colocado logCommand no alladdons.lua
* Removido linha duplicada no wars.lua
* Adicionado os items Special Coin e Premium Token.
* Fixado bug bless.
* Fixado alguns loots de montros.
* Fixado erro na schema.sql
* Update Items Vips.
* Add Lottery System
* Retirado 'dofile' para o configStyller.
* Reestruturado arquivo clean_database.
* Adicionado sistema de guild points.
* Fixado dupla checagem no talkaction war
* Deletado database znote (agora fica no wiki do projeto no github)

## Versão 2021
* Atualização para TFS 1.5
* Adicionado Deathcast channel
* Correção provisória de bug no bless.
* Retirado entrada de itens do shop por onThink
* Alterado para 15 dias o tempo do player inativo perder a house.
* Adicionado addon doll e stamina refill
* Adicionado script para melhor configuração do server (styllerConfig.lua)
* Adicionado raids.
* Adicionado trade offline complexo.
* Alterado todas as spells para free account.
* Reescrito o código de todos os talkactions.
* Adicionado guild broadcast.
* Adicionado war sytem por talkactions.
* Atualizado spells.
* Algumas alterações no mapa.
* Arrumado diversões erros de spawn e mapa.
* Reestruturação para TFS 1.4.

## Versão 2019
* Substituído sistema de vip para premium.
* Reformulado todas as quests do mapa.
* Reformulado para novo sistema de trainers.
* Reformulado todas as houses do mapa.
* Adicionado auction system.
* Adicionado server save.
* Adicionado battlefield evento.
* Adicionado duca evento.
* Adicionado zumbi evento.
* Adicionado event coin e troféus para zumbi evento e duca evento.
* Adicionado trainer offline.
* Adicionado a função eventActive().
* Adicionado achievements.
* Adicionado task system com boss room.
* Removido arquivo compat.lua.
* Adicionado castelo e a Queen Catarine na premium city.
* Adicionado templo de Tiquanda.
* Adicionado daily quest (prêmios ainda não configurados).
* Reformulado o save para cada 3 horas na função onTimer (retirado função onThink).
* Adicionado NPC que vende items por event coins.
* Fixado vários bugs no mapa e no datapack.