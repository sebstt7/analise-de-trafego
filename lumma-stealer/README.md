Análise de tráfego: alerta de Lumma Stealer

Exercício de treino do malware-traffic-analysis.net. Resolvido com orientação de IA.

Cenário

Analista de SOC recebe o alerta ET MALWARE Lumma Stealer Victim Fingerprinting Activity (27/01/2026, 23:05 UTC), ligado ao IP 153.92.1[.]49, porta 80. Objetivo: identificar o computador e o usuário.

Rede: 10.1.21.0/24, domínio win11office[.]com.

Resumo executivo

O computador DESKTOP-ES9F3ML, do usuário Gabriel Wyatt, fez requisições HTTP para whitepepper[.]su (153.92.1[.]49), tráfego associado ao alerta de Lumma Stealer, um malware que rouba informações.

Vítima
Campo	Valor
IP	10.1.21.58
MAC	00:21:5d:c8:0e:f2
Nome do host	DESKTOP-ES9F3ML
Usuário	gwyatt
Nome completo	Gabriel Wyatt
Indicadores de comprometimento (IOCs)
Tipo	Valor
IP	153.92.1[.]49 (TCP 80)
Domínio	whitepepper[.]su
URL	hxxp://whitepepper[.]su/api/set_agent (com parâmetro id)

Hashes SHA256: não extraídos nesta análise.

Como cheguei nas respostas
Item	Método
IP e MAC do cliente	Pacote HTTP para 153.92.1[.]49: camadas IP e Ethernet II
Domínio	Campo Host do cabeçalho HTTP
Nome do host	NBNS (NetBIOS)
Usuário	preencher: filtro usado
Nome completo	preencher: filtro usado

Filtro inicial: http.request and ip.addr == 153.92.1.49

O que aprendi
Partir de um alerta para identificar a máquina e o usuário.
Se o nome do host não aparecer no DHCP, o NBNS é uma alternativa.
preencher com suas palavras
