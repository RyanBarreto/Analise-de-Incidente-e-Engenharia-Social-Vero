# Análise de Incidente de Segurança — Engenharia Social e APK Suspeito

**Autor:** Ryan Barreto  
**Área:** Blue Team | Incident Response | Threat Intelligence | Malware Analysis  
**Data do incidente:** Setembro de 2026  
**Status:** Em investigação

## 1. Visão geral

Este projeto documenta a investigação independente de um incidente de segurança envolvendo engenharia social direcionada, falsa representação de atendimento de um provedor de internet e distribuição de um aplicativo Android suspeito por meio do WhatsApp.

O incidente apresenta indícios de possível comprometimento de informações pessoais e tentativa de fraude financeira.

A investigação busca identificar o vetor de ataque, analisar as evidências disponíveis, avaliar possíveis mecanismos de comprometimento e documentar medidas de contenção e prevenção.

## 2. Objetivos

- Documentar a cronologia do incidente.
- Preservar e analisar evidências digitais.
- Identificar técnicas de engenharia social.
- Investigar o comportamento do APK suspeito.
- Identificar possíveis indicadores de comprometimento.
- Investigar passivamente a infraestrutura associada ao incidente.
- Avaliar hipóteses relacionadas à origem das informações utilizadas.
- Investigar a possível relação com a tentativa de fraude financeira.
- Mapear técnicas identificadas utilizando o MITRE ATT&CK.
- Propor medidas de contenção, recuperação e prevenção.

## 3. Metodologia

A investigação será conduzida por meio de:

- Coleta e preservação de evidências.
- Construção da linha do tempo.
- Análise de engenharia social.
- Análise estática de malware.
- Análise dinâmica em ambiente isolado, quando viável.
- Open Source Intelligence (OSINT).
- Identificação de indicadores de comprometimento.
- Avaliação de riscos.
- Resposta a incidentes.

## 4. Hipóteses investigativas

As seguintes hipóteses serão avaliadas durante a investigação:

- Possível utilização de informações provenientes de sistemas de atendimento.
- Possível exposição de dados pessoais.
- Possível utilização de um trojan bancário ou RAT Android.
- Possível relação entre a distribuição do APK e a tentativa de fraude financeira.

Nenhuma dessas hipóteses deve ser considerada confirmada sem evidências suficientes.

## 5. Ferramentas previstas

- JADX
- APKTool
- MobSF
- VirusTotal
- Wireshark
- CyberChef
- MITRE ATT&CK
- Ferramentas de OSINT

## 6. Status da investigação

- [ ] Coleta e preservação das evidências
- [ ] Construção da linha do tempo
- [ ] Análise de engenharia social
- [ ] Análise estática do APK
- [ ] Análise dinâmica em ambiente isolado
- [ ] Investigação OSINT
- [ ] Identificação de IOCs
- [ ] Mapeamento MITRE ATT&CK
- [ ] Avaliação de riscos
- [ ] Elaboração do relatório final

## 7. Considerações éticas e legais

Este projeto possui finalidade educacional e defensiva.

As investigações serão limitadas a evidências obtidas legitimamente, informações públicas e ambientes de laboratório autorizados.

Dados pessoais serão anonimizados. Amostras potencialmente maliciosas não serão disponibilizadas neste repositório.

A utilização indevida da identidade de uma organização não implica, por si só, responsabilidade dessa organização pelo incidente.


## 7. Critérios de análise e validação

Para garantir a confiabilidade da investigação, as conclusões serão classificadas de acordo com o nível de evidência disponível.

- **Confirmado:** sustentado por evidências técnicas verificáveis.
- **Indício:** existem evidências que apontam para determinada hipótese, mas ainda não são conclusivas.
- **Não confirmado:** não existem evidências suficientes para validar a hipótese.

Cada evidência coletada deverá, quando possível, possuir:

- Identificador único.
- Data e horário da coleta.
- Origem da evidência.
- Descrição técnica.
- Hash SHA-256, quando aplicável.
- Relação com as hipóteses investigativas.

As conclusões deverão ser fundamentadas nas evidências disponíveis, evitando atribuições de autoria ou causalidade sem comprovação.



# Análise de Incidente e Engenharia Social — Caso Vero

## Visão geral

Este repositório documenta a investigação de um possível incidente de engenharia social envolvendo um contato via WhatsApp que abordou a vítima em contexto de suposto suporte relacionado à Vero e enviou um aplicativo Android (`Minha Vero.apk`). Durante a conversa, o contato orientou a desativação do Google Play Protect.

Segundo o relato da vítima, após a instalação o aplicativo fechava ao ser aberto, o Android apresentou um alerta de possível software malicioso e houve dificuldade para desinstalá-lo. Esses relatos motivam a investigação, mas não comprovam, isoladamente, que o APK continha um RAT ou que o aparelho foi controlado remotamente.

## Objetivos

- Preservar e organizar as evidências disponíveis.
- Reconstruir os acontecimentos com datas e horários identificados como preliminares.
- Separar evidências observáveis, relatos e hipóteses.
- Analisar tecnicamente o APK original, caso esteja disponível, sem executá-lo em dispositivos pessoais.
- Investigar possíveis impactos no dispositivo e em aplicativos financeiros.
- Documentar metodologia, limitações e conclusões de forma reproduzível.

## Documentação

- [Timeline — cronologia dos acontecimentos](Timeline/README.md)
- [Hipóteses e vulnerabilidades — plano de investigação](Hipoteses-Vulnerabilidade/README.md)

## Status do projeto

- [x] Estrutura inicial da documentação.
- [x] Cronologia preliminar dos acontecimentos conhecidos.
- [x] Hipóteses e perguntas investigativas iniciais.
- [ ] Conferência das capturas originais, datas, horários e metadados.
- [ ] Preservação do APK original e cálculo de seu SHA-256, caso esteja disponível.
- [ ] Análise estática do APK.
- [ ] Análise dinâmica em ambiente isolado, caso necessária.
- [ ] Verificação documental dos possíveis eventos financeiros.
- [ ] Consolidação dos resultados e relatório final.

## Distinção entre fatos, relatos e hipóteses

- **Evidência observável:** informação diretamente presente em uma captura, arquivo, registro ou artefato preservado.
- **Relato:** informação narrada pela vítima ou por outra pessoa, ainda que não exista confirmação técnica independente.
- **Hipótese:** explicação possível que precisa ser testada.
- **Conclusão:** resultado sustentado pelas evidências e pela análise realizada.

O envio do APK e a orientação para desativar o Play Protect estão registrados na conversa. A natureza maliciosa do arquivo, a existência de funcionalidades de RAT, o eventual acesso remoto, a origem dos dados pessoais e a relação com qualquer atividade financeira permanecem questões em investigação.

## Hipótese sobre possível atividade financeira

Foi relatado que, antes da instalação do APK, não havia empréstimo identificado no celular. Após o episódio, surgiu a suspeita de que os responsáveis poderiam ter tentado obter dinheiro por meio de algum aplicativo financeiro. Também foi levantada a possibilidade de tentativas em aplicativos bancários que não teriam avançado por exigirem senha ou autenticação.

Essa sequência é uma **hipótese investigativa**, não um fato confirmado. É necessário identificar qual operação ocorreu e consultar registros oficiais para distinguir oferta de crédito, simulação, solicitação, contratação, tentativa de transferência e transação concluída. Uma captura que mostre apenas uma oferta de crédito não comprova que um empréstimo foi solicitado ou contratado.

## Segurança e privacidade

- Não instalar nem executar o APK em celular ou computador de uso pessoal.
- Preservar o arquivo original e realizar análises em cópias.
- Fazer análise dinâmica somente em ambiente isolado e controlado.
- Anonimizar nomes, telefones, endereços, identificadores e dados financeiros antes de publicar evidências.
- Avaliar os riscos de compartilhamento antes de enviar o APK a serviços públicos de análise.
- Não atribuir autoria, vínculo com a Vero ou causalidade sem evidências suficientes.

## Autor

Projeto individual de Ryan Barreto, desenvolvido para estudo e construção de portfólio na área de cibersegurança.

---

**Estado:** documentação inicial. Os registros e as conclusões serão atualizados conforme novas evidências forem verificadas.
