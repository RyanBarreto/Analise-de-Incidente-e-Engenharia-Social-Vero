# Registro de evidências

Este registro descreve a organização das evidências e diferencia o conteúdo diretamente visível nas capturas dos relatos e hipóteses ainda não confirmados.

## 1. Pasta `WhatsApp/` — abordagem atribuída à Vero

A pasta reúne seis capturas de uma conversa no WhatsApp com um contato que se apresentou como atendente da Vero.

Nas imagens, o interlocutor:
- aborda a vítima mencionando uma suposta instabilidade na rede;
- utiliza dados pessoais para dar credibilidade ao contato;
- envia um arquivo chamado `Minha Vero.apk`, identificado na conversa como APK de 4,8 MB;
- solicita que a vítima desative temporariamente o Google Play Protect para instalar o arquivo;
- insiste na instalação e justifica o aplicativo como uma atualização destinada a melhorar o sinal;
- recebe da vítima relatos de que o aplicativo fecha ao ser aberto, é identificado pelo celular como malware e apresenta dificuldade de desinstalação.

As capturas documentam a abordagem, a distribuição do APK e a tentativa de contornar uma proteção do Android. Elas não identificam, por si só, a funcionalidade interna do APK. Portanto, a classificação como RAT/trojan permanece uma hipótese até que o arquivo original seja obtido e analisado com segurança.

## 2. Pasta `99Pay/` — possível consequência financeira relatada

A pasta reúne a captura de tela do aplicativo 99Pay e deve ser interpretada em conjunto com o relato do incidente.

Segundo o relato do responsável pelo caso, após a instalação do APK, os responsáveis pelo golpe possivelmente obtiveram acesso remoto ao celular e tentaram realizar uma operação financeira, que poderia envolver contratação de empréstimo e/ou transferência de dinheiro. Essa é uma informação relatada para a investigação e ainda precisa ser corroborada por registros específicos da operação.

A captura atualmente catalogada como `EV-007-oferta-99pay.png` mostra a tela inicial do 99Pay com uma oferta de empréstimo de até R$ 4.840,00. Isoladamente, ela não demonstra que um empréstimo foi solicitado, aprovado ou contratado, nem comprova uma transferência. Por isso, a imagem funciona como evidência contextual relacionada ao relato, e não como comprovação da transação suspeita.

Para confirmar a tentativa financeira, seriam úteis capturas do histórico de transações, notificações do aplicativo, solicitação de empréstimo, comprovante ou mensagem de erro/cancelamento, sempre ocultando dados pessoais e financeiros antes de qualquer publicação.

## 3. Relação investigativa entre as pastas

A hipótese de trabalho é que a abordagem pelo WhatsApp levou à instalação de um APK malicioso e que o possível acesso obtido ao dispositivo foi posteriormente usado em uma tentativa de fraude financeira no 99Pay.

A sequência é compatível com o relato apresentado, mas a relação causal ainda não está tecnicamente comprovada. A investigação deverá verificar separadamente:
1. a origem e o comportamento do APK;
2. se houve efetivo acesso remoto ou controle do dispositivo;
3. se ocorreu uma tentativa de empréstimo ou transferência;
4. se há evidências que conectem a atividade financeira ao APK e ao contato do WhatsApp.

Não apresentar a hipótese como fato confirmado até que existam evidências técnicas ou registros financeiros que a sustentem.

## 4. Inventário e integridade

Os hashes SHA-256 abaixo correspondem às cópias tratadas incluídas neste pacote, não aos arquivos originais recebidos. Os recortes e a anonimização podem alterar os bytes em relação aos originais.

| ID | Arquivo | Descrição | SHA-256 |
|---|---|---|---|
| EV-001 | [WhatsApp/EV-001-contato-inicial.png](WhatsApp/EV-001-contato-inicial.png) | Contato inicial com dados pessoais e alegação de instabilidade | `84e95f2b8d88fd3abf8fb33e248424d42e83cb13de9d122ce60fc7d540f15871` |
| EV-002 | [WhatsApp/EV-002-envio-apk.png](WhatsApp/EV-002-envio-apk.png) | Envio do APK Minha Vero.apk, 4,8 MB | `2de489526a9b594872685d2bf5eacbed81d161cced871eebd09060bcedb6d64e` |
| EV-003 | [WhatsApp/EV-003-play-protect.png](WhatsApp/EV-003-play-protect.png) | Solicitação de desativação do Play Protect | `75b6d36850a5efd22975ec3a5c398fd3419837a907a21cdfea9312f7335dbab0` |
| EV-004 | [WhatsApp/EV-004-relato-instalacao.png](WhatsApp/EV-004-relato-instalacao.png) | Relato de instalação, alerta de malware e dificuldade de remoção | `dbfa977b4f06117e219d21655430ecc336888c6bcb6293b178d8102a34f64ce1` |
| EV-005 | [WhatsApp/EV-005-justificativa.png](WhatsApp/EV-005-justificativa.png) | Justificativa de melhoria do sinal | `178efc73e7063aa35a91568348e4b3fe9b0ee90c3c6b915cfac2f03156384397` |
| EV-006 | [WhatsApp/EV-006-encerramento.png](WhatsApp/EV-006-encerramento.png) | Encerramento e bloqueio do contato | `43ac52755b12e3b346dd8ac2178e45be016d21689620166c78cc59dbd5fb2458` |
| EV-007 | [99Pay/EV-007-oferta-99pay.png](99Pay/EV-007-oferta-99pay.png) | Tela inicial com oferta de crédito; contexto do relato de possível tentativa financeira, sem comprovação da transação | `6e7dc3035f541257513d9f471b18ccc185d1aee3d95e6e09c33312ebef19f26e` |

## 5. Limitações atuais

- O APK original ainda não foi analisado nesta documentação.
- Não há, neste conjunto, prova técnica de RAT, controle remoto ou persistência.
- A captura EV-007 não comprova uma solicitação de empréstimo ou transferência.
- A relação entre a instalação do APK e a possível atividade financeira permanece como hipótese investigativa.
- Fuso horário e integridade dos arquivos originais ainda não foram verificados.

Os arquivos originais devem ser preservados em armazenamento privado e não devem ser substituídos pelas cópias recortadas/anonimizadas.
