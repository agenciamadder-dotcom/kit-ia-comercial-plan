# Plano Comercial 2027

Uma skill de IA que monta com você o plano comercial de 2027 em uma página: cliente ideal, metas, funil, cadência de prospecção, roteiro de vendas e campanhas do 1º trimestre.

É o método que a [Madder](https://madder.com.br) usa para montar o comercial dos clientes, aberto numa versão para você fazer sozinho.

## O que você recebe

| Módulo | Sai com |
|---|---|
| 1. Cliente ideal | Para quem vender primeiro e quem evitar |
| 2. Metas de trás para frente | A meta do trimestre virada em contatos por semana |
| 3. Funil e motivos de perda | Onde as vendas se perdem e o que corrigir primeiro |
| 4. Cadência de prospecção e reativação | Quem abordar, por qual canal e quantas vezes |
| 5. Roteiro de vendas e objeções | O que falar em cada etapa |
| 6. Campanhas do 1º trimestre | O calendário de janeiro a março e os anúncios a produzir |

No final, a IA monta o plano numa página, com as decisões pendentes e as ações da primeira semana de janeiro.

## Como usar

### No Claude (skill)

1. Baixe este repositório: botão **Code → Download ZIP**.
2. No Claude, abra **Configurações → Capacidades → Skills**, clique em **Enviar skill** e escolha o ZIP. (Os nomes dos menus podem mudar. Skills exigem um plano pago do Claude.)
3. Numa conversa nova, escreva: **"Vamos montar meu plano comercial 2027"**.

No Claude Code, copie a pasta para `~/.claude/skills/plano-comercial-2027/`.

### No ChatGPT, no Gemini ou em outra IA

Use o arquivo [`kit-prompts.md`](kit-prompts.md): são 6 prompts para copiar e colar, na ordem.

Prefere o kit em PDF? Baixe em https://kit-ia.madder.com.br/kit-ia-planejamento-comercial-2027

## Arquivos

```
SKILL.md                  instruções principais da skill
modulos/                  um arquivo por módulo
modelo-plano-1-pagina.md  o modelo do plano final
kit-prompts.md            os 6 prompts para qualquer IA
```

## Cuidados

- A IA não conhece os seus números: quanto mais dados reais você der, melhor o plano. O que for estimativa vem marcado.
- Questões trabalhistas, fiscais e regras de publicidade do seu setor devem ser validadas com um profissional.

## Quer ajuda para colocar em prática?

A Madder implanta CRM, automações, time comercial e mídia. Agende uma Sessão de Planejamento sem custo: https://madder.com.br

## Licença

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt_BR): você pode usar, adaptar e compartilhar, citando a Madder, sem uso comercial, e mantendo a mesma licença.
