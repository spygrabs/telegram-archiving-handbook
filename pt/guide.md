# Como fazer backup de canal no Telegram pelo celular (iPhone e Android) e migrar fóruns

[English](../README.md) · [Русский](../README.ru.md) · Português · [Español](../es/guide.md) · [FAQ e Segurança](faq-and-security.md) · Equipe SpyGrabs · 25 de dezembro de 2026, UTC

Precisa salvar aulas, documentos ou o histórico de um canal do Telegram direto no **iPhone ou Android sem usar computador**? Para uma cópia local no PC, comece pelo **Telegram Desktop**. Para guardar poucas mensagens, use as *Mensagens Salvas*. Quando você precisa coletar postagens em lote pelo celular ou migrar um canal ou fórum com tópicos para o seu próprio arquivo privado, o [SpyGrabs](https://spygrabs.pro/pt/) oferece exportação no chat do bot e migração direta dentro do Telegram.

> **Aviso de independência:** o SpyGrabs é um serviço comercial independente para arquivamento e migração no Telegram, em operação desde **20 de junho de 2025**, e **não é afiliado à Telegram FZ-LLC**. Este repositório reúne guias públicos e dados de referência; o código do serviço é proprietário.

---

## Qual método de backup no Telegram escolher?

| Método | Onde a cópia fica | Funciona no celular sem PC? | Acesso offline | Observações |
| --- | --- | --- | --- | --- |
| **Salvar um arquivo** | Galeria ou pasta Arquivos | Sim | Sim, após salvar no aparelho | Guarde a legenda junto para não perder o contexto |
| **[Telegram Desktop](../en/01-telegram-export-limits.md)** | Pasta local em HTML ou JSON | Não (exige PC/Mac) | Sim, com anexos baixados | Sem serviço externo; ideal para arquivo em disco |
| **Mensagens Salvas** | Seu chat privado na nuvem | Sim | Depende do cache do Telegram | Bom para poucos posts; sem estrutura de pastas |
| **Exportar para o chat do SpyGrabs** | Conversa com [@spygrabsplus_bot](https://t.me/spygrabsplus_bot) | **Sim (iPhone e Android)** | Salve os arquivos no aparelho | Até **999 posts** por execução ou intervalo; filtros por tipo |
| **Migrar para seu canal privado** | Seu canal privado ou grupo com tópicos | **Sim (iPhone e Android)** | Rode o Desktop Export se quiser cópia em disco | Mantém álbuns e **tópicos de fórum** organizados no Telegram |

Ter acesso de leitura a um canal não substitui a autorização de uso. Antes de usar qualquer ferramenta externa, confirme se você é o autor ou tem permissão para arquivar e transferir os materiais.

---

## Exportar no celular vs. migrar para canal ou fórum privado

1. **Exportação em lote no chat do bot:** recebe vídeos, fotos, áudios, documentos e textos diretamente na conversa com [@spygrabsplus_bot](https://t.me/spygrabsplus_bot), sem depender de computador. Cada execução cobre até **999 postagens** (ou um intervalo definido por links de início e fim). Canais maiores podem ser exportados em intervalos consecutivos.
2. **Migração direta de canal ou fórum com tópicos:** publica postagens, álbuns e tópicos inteiros diretamente no seu próprio canal privado ou grupo com tópicos. Em fóruns, uma única compra de migração cobre todos os tópicos do grupo selecionado (processados por tópico).

### Requisitos para o canal ou grupo de destino

Se você pretende enviar os posts para um canal ou grupo que já criou, confira três pontos antes de iniciar:
- Você deve ser o **criador** do canal ou grupo de destino.
- O destino **não pode ter nome de usuário público** (`@username`).
- O destino **não pode ter grupo de comentários/discussão vinculado**.

Para conferir uma migração com segurança antes de apagar qualquer origem, use o [protocolo de teste com dois tópicos](../MIGRATION-TEST.md).

---

## O que os dados reais mostram sobre canais do Telegram (697.078 itens)

Por que usar apenas um filtro de vídeo pode deixar a parte mais importante do seu backup para trás? Entre **22 de julho e 30 de agosto de 2026**, a equipe do SpyGrabs analisou **866 diagnósticos de canais** e contabilizou **697.078 itens**:

| Categoria de conteúdo | Quantidade | Participação |
| --- | ---: | ---: |
| **Fotos** | 304.242 | 43,6% |
| **Vídeos** | 219.378 | 31,5% |
| **Textos** | 152.060 | 21,8% |
| **Áudios (incl. mensagens de voz)** | 10.857 | 1,6% |
| **Documentos (PDFs e arquivos)** | 10.541 | 1,5% |
| **Total analisado** | **697.078** | **100,0%** |

- **31,5% vídeos vs. 68,5% outros formatos:** apenas **31,5%** dos itens eram vídeos; os outros **68,5%** (**477.700 itens**) correspondiam a fotos, textos explicativos, áudios e documentos PDF.
- **Dica prática:** antes de aplicar filtros de mídia, verifique se há roteiros em texto ou PDFs complementares ligados aos vídeos. Os números completos e o arquivo CSV agregado estão disponíveis em [RESEARCH.md](../RESEARCH.md) e [data/channel-items-2026-08-30.csv](../data/channel-items-2026-08-30.csv).

---

## Quando não usar migração por terceiros

- **Conteúdo pago com Telegram Stars** e **Chats Secretos** (exclusivos de cada aparelho) ficam fora do escopo.
- **Links externos** (YouTube, Vimeo, GetCourse, Google Drive) permanecem como links; o arquivo hospedado fora do Telegram não é baixado automaticamente.
- **Listas de inscritos ou participantes** não são coletadas.

---

[Próximo: Preços, Segurança e Perguntas Frequentes →](faq-and-security.md) · [Site oficial em português](https://spygrabs.pro/pt/) · [Canal @spygrabs](https://t.me/spygrabs)
