# Caderneta do Criador — Plano
App instalável para criadores e donos de animais, ligada à página Momentos com Lucy e Lua (cadelas de Gutemberg).
Ideia central: a pessoa instala, adiciona o animal (nome, espécie, raça, foto) e passa a gerir tudo num só sítio.

## Para quem
- Criadores (cães, gatos, aves, coelhos, peixes, répteis) que hoje apontam em papel/WhatsApp.
- Donos com vários animais que esquecem vacinas e desparasitação.

## Como funciona (simples, 3 passos)
1. Instalar a app (PWA, ícone no telemóvel, funciona offline).
2. Adicionar animal: nome, espécie (lista: cão, gato, ave, coelho, peixe, réptil, outro), raça, sexo, nascimento, foto.
3. Gerir: cada animal tem ficha com linha do tempo.

## Funcionalidades v1 (grátis)
- Ficha por animal com foto e dados.
- Saúde: vacinas, desparasitação, consultas — com data da próxima e lembrete visual (em atraso / esta semana).
- Peso e notas.
- Gastos: ração, veterinário, outros — total por animal e por mês.
- Reprodução (opcional por animal): cio, cruzamento, gestação estimada, ninhada registada.
- Funciona offline; dados guardados no telemóvel.

## Pro (3,99 €/mês) — fase 2
- Animais ilimitados (grátis: só 1 animal — decisão de Gutemberg para levar ao pagamento mais cedo; quem tem 2 ou mais, que é o criador típico, entra logo no Pro).
- Lembretes com notificação.
- Ficha de entrega/adoção do filhote em PDF com histórico de saúde (objetivo é adoção responsável, não venda — decisão de Gutemberg em 2026-12-13; nada de custo por ninhada para precificar).
- Cópia de segurança na nuvem e sincronização entre telemóveis.
- Relatórios de gastos e ninhadas.

## Meta 500 €/mês
- 125 assinantes Pro a 3,99 €, ou mistura: 80 Pro (319 €) + vendas de fichas/serviços.
- Aquisição: página Momentos com Lucy e Lua (conteúdo real com as cadelas a usar a app),
  grupos de criadores no Facebook/WhatsApp, parcerias com pet shops e veterinários locais.

## Construção
- v1: site/app instalável no GitHub Pages (como a Calculadora 3D), sem custos.
- Pagamentos Pro: Stripe (link de pagamento) na fase 2, sem servidor no início.
- Nome a confirmar: "Caderneta do Criador" ou ligar à marca Lucy e Lua.

## Riscos e cuidados
- Não dar conselhos veterinários; só registo e lembretes. Em emergência, veterinário.
- Dados dos utilizadores: na v1 ficam só no telemóvel (privacidade simples).
- Validar antes de cobrar: 20 utilizadores reais da página a usar durante 2 semanas.
