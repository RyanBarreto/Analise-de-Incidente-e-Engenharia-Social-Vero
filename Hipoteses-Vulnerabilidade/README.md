# Hipóteses e vulnerabilidades — Plano de investigação

## Objetivo

Reunir perguntas investigativas sobre o contato via WhatsApp, o APK enviado e os possíveis impactos no dispositivo e em aplicativos financeiros. As hipóteses não são conclusões: cada uma deverá ser testada com evidências adequadas.

## Contexto conhecido

- Houve contato via WhatsApp em contexto de suposto suporte relacionado à Vero.
- Foi enviado um arquivo chamado `Minha Vero.apk`, com tamanho informado de aproximadamente 4,8 MB.
- O contato orientou a desativação do Google Play Protect.
- A vítima relatou que instalou o aplicativo, que fechava ao ser aberto.
- A vítima relatou alerta do Android sobre possível software malicioso e dificuldade para desinstalar o aplicativo.
- Foi levantada suspeita de atividade financeira posterior, ainda sem comprovação documental suficiente.

## H-01 — O APK era malicioso?

**Pergunta:** O arquivo `Minha Vero.apk` contém código ou comportamento malicioso?

**Justificativa:** O envio de um APK por WhatsApp acompanhado de orientação para desativar o Play Protect é suspeito, mas não prova, isoladamente, que o arquivo seja malicioso.

**Investigação:** obter e preservar o APK original; calcular SHA-256; inspecionar assinatura, manifesto, permissões, componentes e código; realizar análise estática com ferramentas como JADX, APKTool ou MobSF.

**Status:** Não verificado.

## H-02 — O APK possuía funcionalidades de RAT ou acesso remoto?

**Pergunta:** O aplicativo permitia controle remoto, monitoramento ou acesso não autorizado ao dispositivo?

**Justificativa:** RAT foi levantado como possibilidade, mas ainda não há análise técnica do APK que sustente essa classificação.

**Investigação:** examinar permissões, serviços, receptores, acessibilidade, inicialização, comunicação de rede e possíveis mecanismos de comando remoto. Análise dinâmica, se necessária, somente em laboratório isolado.

**Status:** Hipótese não confirmada.

## H-03 — A orientação para desativar o Play Protect buscava contornar uma proteção do Android?

**Pergunta:** A orientação foi dada para facilitar a instalação ou execução do APK?

**Justificativa:** A instrução aparece na conversa. Sua finalidade exata não foi comprovada.

**Investigação:** preservar a mensagem, analisar o contexto e comparar a instrução com o comportamento observado. Não afirmar que houve efetivo contorno técnico sem evidências do dispositivo ou do APK.

**Status:** Orientação documentada; intenção não confirmada.

## H-04 — Houve comprometimento efetivo ou acesso remoto ao aparelho?

**Pergunta:** Um terceiro conseguiu acessar ou controlar o celular após a instalação?

**Justificativa:** A instalação e os relatos posteriores justificam a investigação, mas não demonstram que o acesso remoto ocorreu.

**Investigação:** verificar aplicativos instalados, permissões concedidas, acessibilidade, notificações e registros disponíveis; correlacionar eventos do aparelho com a timeline e com os recursos encontrados no APK.

**Status:** Não verificado.

## H-05 — Houve tentativa de obter dinheiro por aplicativo financeiro?

**Pergunta:** Após a instalação, alguém tentou solicitar crédito, contratar empréstimo ou movimentar dinheiro por meio de aplicativo financeiro?

**Justificativa:** Foi relatado que, antes da instalação, não havia empréstimo identificado no celular. Depois surgiu a suspeita de tentativa de obtenção de dinheiro por meio de aplicativo financeiro.

**Investigação:** identificar aplicativo e operação; distinguir oferta, simulação, proposta, solicitação, contratação e transferência; consultar histórico e registros oficiais; registrar status, datas e horários; proteger dados pessoais e financeiros nas evidências públicas.

**Status:** Relato pendente de comprovação.

## H-06 — Houve tentativas de acesso a aplicativos bancários que foram impedidas por autenticação?

**Pergunta:** Os responsáveis tentaram acessar aplicativos bancários, mas não concluíram o acesso por causa de senha, autenticação multifator ou outra proteção?

**Justificativa:** Essa possibilidade faz parte da teoria do caso, mas não há evidência suficiente de que tentativas bancárias tenham ocorrido ou tenham sido bloqueadas por autenticação.

**Investigação:** verificar notificações oficiais de login, bloqueio, redefinição de senha e autorização de dispositivo; consultar os bancos por canais oficiais; não tentar reproduzir acessos.

**Status:** Especulativa; sem evidência confirmatória.

## H-07 — Uma eventual atividade financeira foi causada pelo APK?

**Pergunta:** Existe relação técnica e temporal demonstrável entre a instalação e uma eventual tentativa de empréstimo ou movimentação financeira?

**Justificativa:** Proximidade temporal não estabelece causalidade. É necessário demonstrar que o APK tinha capacidade relevante e que os eventos estão relacionados.

**Investigação:** estabelecer horários exatos; obter registros oficiais da operação; analisar funcionalidades do APK; correlacionar evidências independentes antes de atribuir causalidade.

**Status:** Não verificado.

## H-08 — Como o contato obteve informações sobre a vítima?

**Pergunta:** As informações vieram de vazamento, engenharia social, fonte pública, acesso indevido ou outra origem?

**Justificativa:** O contato aparentava conhecer informações contextuais, mas a origem não está estabelecida.

**Investigação:** listar exatamente quais informações eram conhecidas; avaliar se eram públicas ou já haviam sido compartilhadas; considerar fontes alternativas; não atribuir a origem a uma empresa ou sistema sem evidências.

**Status:** Origem desconhecida.

## H-09 — O contato tinha vínculo legítimo com a Vero?

**Pergunta:** A pessoa ou o número eram de representante, funcionário ou prestador autorizado da Vero?

**Justificativa:** O contexto da conversa não comprova vínculo legítimo.

**Investigação:** validar o contato por canais oficiais obtidos independentemente da conversa; preservar número, perfil e mensagens; não usar links ou telefones fornecidos pelo próprio contato como única validação.

**Status:** Não confirmado.

## Classificação dos resultados

- **Confirmada:** evidências suficientes e verificáveis sustentam a hipótese.
- **Parcialmente confirmada:** parte da hipótese foi sustentada, mas ainda há elementos não demonstrados.
- **Não confirmada:** as evidências disponíveis não a sustentam até o momento.
- **Refutada:** evidências confiáveis contradizem a hipótese.
- **Inconclusiva:** dados insuficientes para decidir.

Não classificar uma hipótese como confirmada apenas por coincidência temporal, relato isolado ou comportamento suspeito.

## Cuidados com as evidências

- Preservar originais e trabalhar com cópias.
- Registrar hash SHA-256, origem, data de coleta e responsável.
- Não executar o APK em dispositivos pessoais.
- Fazer análise dinâmica somente em ambiente isolado.
- Anonimizar dados pessoais e financeiros antes de publicar capturas.
- Avaliar riscos de compartilhamento antes de enviar amostras a serviços públicos.

## Próximas etapas

1. Conferir as capturas originais e o registro de evidências.
2. Confirmar se o APK original ainda está disponível.
3. Identificar precisamente a atividade financeira e buscar registros oficiais.
4. Realizar análise estática do APK, caso a amostra esteja disponível.
5. Atualizar cada hipótese com os resultados e as evidências correspondentes.

---

**Estado:** plano inicial de investigação. Todas as hipóteses permanecem abertas até a obtenção e análise das evidências.
