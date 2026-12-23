# O que mudou em cada versão

## 20261222-spiritus35 (22/12/2026)
- Rede inteira mais leve: menos processador e menos memória
- Servidores ligam mais rápido
- Melhorias gerais e correções

## 20261221-spiritus31 (21/12/2026)
- Novo modo no Duels: Block Fight (1v1 e 2v2), com 3 mapas
- Correção: bots agora completam a sala de 8 do Block Sumô

## 20261219-spiritus30 (19/12/2026)
- Correções e melhorias gerais

## 20261219-spiritus29 (19/12/2026)
- Novo: instalador da rede no SpiritusMC (instala a rede completa e atualizada em qualquer pasta)
- Correção: servidores no Linux agora ligam certo já na primeira vez

## 20261218-spiritus28 (18/12/2026)
- Correções no Fireball Fight e no Bed Rush

## 20261217-spiritus27 (17/12/2026)
- Correções no Bed Fight e no Fireball Fight

## 20261217-spiritus26 (17/12/2026)
- Correção: o "Corrigir agora" do SpiritusMC agora baixa e instala os plugins novos quando nenhum servidor tem a versão nova

## 20261217-spiritus25 (17/12/2026)
- Implementação de Bed Fight, Fireball Fight e Bed Rush
- Otimização e Melhorias no Launcher

## 20261216-spiritus23 (16/12/2026)
- Melhoria geral no sistema de bots do Bed Wars e Sky Wars

## 20261216-spiritus22 (16/12/2026)
- Correção de bugs e melhorias

## 20261215-spiritus21 (15/12/2026)
- Login: nick de conta original (Minecraft comprado) agora só entra pelo Minecraft original; pirata com esse nick é recusado com o aviso para usar outro nick (opção login.original-only no config do proxy)
- Login: conta criada no Minecraft pirata continua de quem a criou, mesmo se alguém comprar ou trocar o nick de uma conta original para o mesmo nome; o dono de verdade liga as duas com /premium depois de entrar com a senha

## 20261215-spiritus20 (15/12/2026)
- Login: quem está no Minecraft original e caiu como pirata (falha na verificação da Mojang) não fica mais preso como pirata por horas: ao entrar de novo, a rede confere pela Mojang outra vez
- Login: novo /original na tela de login para quem está no Minecraft original e caiu como pirata (sai e, ao entrar de novo, entra verificado, sem senha e com a skin)

## 20261215-spiritus19 (15/12/2026)
- Segurança: quem entra pelo Minecraft pirata usando o nick de uma conta original agora sempre precisa da senha (antes a sessão por IP deixava entrar)
- Conta que já entrou pelo original fica travada no original: pirata não entra nela nem sabendo a senha
- Corrigido: reconectar rápido podia deixar o jogador sem login
- Corrigido: o título da tela de confirmação do registro (lã verde) aparecia cortado; títulos longos de menus agora se ajustam sem cortar palavras
- Log de atualização: o que mudou aparece no console de todos os servidores e do proxy, no /update e no SpiritusMC
- Lobby: a cabeça do Discord agora alterna entre as redes da identidade (Discord, Instagram, X, YouTube e TikTok), o holograma muda junto e clicar nela manda o link clicável no chat
- Sky Wars: a picareta de escolher kit não gasta mais nem quebra ao bater ou quebrar blocos (sala de espera e cabines)
- Sky Wars: clicar na picareta dentro da cabine abre o menu de kit sem fechar sozinho nem ficar piscando
- Motor da rede atualizado (Spiritus e SpiritusCord 20261215a): anti-crash mais completo nos servidores e no proxy, bloqueio de pacote compactado gigante no proxy e hologramas/NPCs aparecendo certo para quem acabou de entrar
- As atualizações agora também trazem o motor (spiritus.jar e SpiritusCord.jar): ele fica esperando e entra sozinho quando cada servidor ligar pelo SpiritusMC (o anterior fica guardado)
- Correções de bugs e melhorias

## 20261215-spiritus18 (15/12/2026)
- Sistema de atualizações: aviso ao ligar, /update (Dono/Gerente) e o SpiritusMC atualiza tudo e reabre sozinho, tudo assinado pelo SpiritDEV
- A rede avisa quando algum servidor está com o plugin desatualizado (mesmo desligado) e corrige com um clique ou /update sincronizar
- Contas originais: quem troca de nick na Mojang entra com o nick novo e leva estatísticas, cargo, coins, amigos, clã e cosméticos
- Verificação automática de conta original (sem /premium) e /spiritusauth renomear para a equipe
- SpiritusMC: opções de evento de Natal e dia/noite pelo horário de Brasília (vale na rede toda, sem reiniciar)
- SpiritusMC: modo terminal para VPS Linux sem tela (liga um por vez, controla a RAM, salas dormem)
- SpiritusMC no Windows recompilado (bem menos alarme falso do Windows Defender)
- Build Battle: bots com milhares de construções diferentes por tema, voando em volta e votando pela construção
