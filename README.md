# Tormenta20 — Auras

Transforme habilidades em auras que compartilham seus efeitos com os personagens dentro do alcance configurado. Quando um personagem sai da área, os efeitos compartilhados são removidos automaticamente.

**Versão:** 0.2.4 · **Foundry VTT:** 14.370 ou superior · **Sistema:** Tormenta20 1.6.7 ou superior.

## Instalação

Copie o endereço abaixo e cole no campo **URL do manifesto** de **Instalar módulo** no Foundry. No The Forge, use **Install via Manifest URL** na área de módulos personalizados do Bazaar.

```text
https://github.com/Angorazin/auras-t20/releases/latest/download/module.json
```

Depois, ative **Tormenta20 — Auras** no mundo e recarregue a página do mestre e dos jogadores. Mantenha um mestre conectado para sincronizar os efeitos.

O ZIP para instalação manual está na [página de versões](https://github.com/Angorazin/auras-t20/releases).

## Como usar

1. Abra uma habilidade de uma ficha que você possa editar e clique no pequeno botão **Aura**.
2. Configure raio, cor e preenchimento.
3. Escolha quem recebe o efeito pela atitude dos tokens: amigável, indiferente/neutro, hostil ou secreto. Amigável e o próprio emissor vêm selecionados por padrão.
4. Mantenha **Acompanhar o efeito real do poder** para compartilhar os efeitos mecânicos da habilidade.
5. Use a habilidade normalmente. Se ela cria uma ativação temporária ou sustentada, aplique o efeito no próprio emissor pelo fluxo normal do sistema.

O acompanhamento preserva os dados e filtros dos efeitos do sistema. Os aprimoramentos de PM são calculados pelo Tormenta20. Opções de dano que são opcionais na habilidade continuam opcionais no ataque do destinatário.

Uma habilidade que tenha somente descrição, sem efeito mecânico, precisa de um efeito configurado ou do modo manual. Configurar a aura não lança a habilidade nem cobra PM.

Também há acesso nas ferramentas de **Notas**, nas **Configurações da mesa** e no ícone da linha do item em fichas com os controles padrão. Nenhuma janela abre automaticamente ao entrar no mundo.

## Cena e diagnóstico

O mestre pode conferir a cena usada no cálculo, sincronizar as auras na cena aberta e consultar o diagnóstico de personagens, distâncias e efeitos. A opção **Voltar à cena ativa** restaura o uso da cena ativa do mundo.

## Novidades da 0.2.4

- Janela de configuração com os estilos originais da 0.2.2.
- Botão compacto **Aura** na ficha, com 26 px de altura.
- Formulários e lógica de compartilhamento preservados da 0.2.2.

## Validação e suporte

O projeto passou por 67 testes automatizados locais. Eles não substituem a conferência em uma mesa real com seus módulos e fichas.

Para relatar um problema, abra uma [issue](https://github.com/Angorazin/auras-t20/issues) informando as versões do Foundry, do Tormenta20 e deste módulo, os passos para reproduzir e uma captura do problema. Remova informações pessoais antes de compartilhar diagnósticos ou arquivos.

Desenvolvido por **Mesas do Angorá** · [Angorazin](https://github.com/Angorazin).
