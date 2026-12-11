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

## 8. Sobre o autor

Estudante de Ciência da Computação na FIAP, com interesse em segurança cibernética, Blue Team, operações SOC, investigação de ameaças e resposta a incidentes.
