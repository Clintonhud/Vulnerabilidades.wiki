# Vulnerabilidades em Sistemas de Software IoT
Este Catálogo de Vulnerabilidades de Software para Internet das Coisas (IoT) é um artefato que tem o objetivo de apoiar os profissionais da área de segurança, projetistas e desenvolvedores de sistemas de software IoT. Ele apresenta uma compilação de vulnerabilidades comumente encontradas em sistemas de software IoT e evidênciadas tanto em trabalhos da literatura técnica quanto em portais de projetos providos por empresas da área. O catálogo dispõem também de informações detalhadas sobre as vulnerabilidades e possíveis recomendações para sua mitigação.

| Nome | Referencias|
|:-------:| :---------:|
|[Acesso a Links Maliciosos](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#acesso-a-links-maliciosos)|[8] [35] [17]|
|[Bloqueio de Conta](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#bloqueio-de-conta) |[40]|
|[Quebra de Autenticação](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#quebra-de-autentica%C3%A7%C3%A3o)|[4] [5] [13] [17] [23]|
|[Estouro de Buffer](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#estouro-de-buffer)|[1] [6] [9] [17] [25] [31] [38]|
|[Arquitetura Centralizada](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#arquitetura-centralizada)|[24] [32] [36]|
|[Interferência de Canal](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#interfer%C3%AAncia-de-canal)|[6] [7] [8] [19] [29] [31] [33] [34] [35] [36] [38]|
|[Canal de Voz](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#canal-de-voz)|[8] [19]|
|[Sobrecarga de Comunicação](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#sobrecarga-de-comunica%C3%A7%C3%A3o)|[32]|
|[Configurar a Rede Repetidamente](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#configurar-a-rede-repetidamente)|[10]|
|[Inconsistência de Dados](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#inconsist%C3%AAncia-de-dados)|[8]|
|[Vazamento ou Violação de Dados](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#vazamento-ou-viola%C3%A7%C3%A3o-de-dados)|[1] [7] [8] [13] [14] [22] [23] [25] [26] [30] [34] [36] [37]|
|[Configuração Padrão](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#configura%C3%A7%C3%A3o-padr%C3%A3o)|[10] [19] [23] [24] [35]|
|[Falsificação de Dispositivo](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falsifica%C3%A7%C3%A3o-de-dispositivo) |[5] [8] [18] [21] [25] [39]|
|[Escuta Clandestina](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#escuta-clandestina)|[5] [11] [17] [19] [22] [23] [24] [33] [38] [39]|
|[Vazamento de Emanações Eletromagnéticas](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#vazamento-de-emana%C3%A7%C3%B5es-eletromagn%C3%A9ticas)|[10] [19] [20] [24] [30]|
|[Restrições de Energia](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#restri%C3%A7%C3%B5es-de-energia)|[16] [22] [24] [26] [30]|
|[Nó Falso/Malicioso](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#n%C3%B3-falsomalicioso) |[4] [6] [7] [8] [10] [11] [12] [17] [24] [33] [34] [38]|
|[Comunicação Heterogênea](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#comunica%C3%A7%C3%A3o-heterog%C3%AAnea)|[10] [11] [19] [25] [26] [30] [35]|
|[Interação Heterogênea](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#intera%C3%A7%C3%A3o-heterog%C3%AAnea)|[8] [10] [11] [19]|
|[Identificação do Fornecedor do Produto](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#identifica%C3%A7%C3%A3o-do-fornecedor-do-produto)|[19]|
|[Gerenciamento de Acesso Inseguro](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#gerenciamento-de-acesso-inseguro)   |[4] [8] [9] [11] [13] [18] [21] [24] [27] [37]|
|[Componentes inseguros de terceiros](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#componentes-inseguros-de-terceiros) |[40]|
|[Transferência e Armazenamento Inseguros de Dados](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#transfer%C3%AAncia-e-armazenamento-inseguros-de-dados)  |[5] [9] [10] [11] [16] [19] [25] [26] [30] [36] [37] [38] [39]|
|[Firmware Inseguro](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#firmware-inseguro) |[1] [4] [5] [10] [23] [24] [31] [35]|
|[Inicialização Insegura](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#inicializa%C3%A7%C3%A3o-insegura)|[24] [30] [31]|
|[Configuração de Interface Insegura](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#configura%C3%A7%C3%A3o-de-interface-insegura) |[11] [31]|
|[Gestão Insegura de Dados](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#gest%C3%A3o-insegura-de-dados) |[5] [11] [26] [33] [37]|
|[Senha Insegura](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#senha-insegura) |[3] [5] [36] [37]|
|[Interface Física Insegura](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#interface-f%C3%ADsica-insegura)  |[31]|
|[Servidor Inseguro](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#servidor-inseguro)|[14] [18] [30]|
|[Software Inseguro](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#software-inseguro)  |[5] [15] [23] [24] [31] [33]|
|[Controle de Tráfego Inseguro](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#controle-de-tr%C3%A1fego-inseguro)|[29]|
|[Mecanismos de Atualização Inseguros](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#mecanismos-de-atualiza%C3%A7%C3%A3o-inseguros) |[11]|
|[Testes Insuficientes](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#testes-insuficientes)|[5] [24]|
|[Conhecimento do Sistema](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#conhecimento-do-sistema)|[5] [12] [15]|
|[Falta de Monitoramento Ativo de Dispositivos](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-monitoramento-ativo-de-dispositivos) |[5]|
|[Falta de Mecanismos de Autenticação Adequados](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-mecanismos-de-autentica%C3%A7%C3%A3o-adequados) |[2] [5] [6] [8] [11] [16] [18] [21] [25] [27] [28] [30] [36] [37] [38]|
|[Falta de Proteção de Canais Laterais](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-prote%C3%A7%C3%A3o-de-canais-laterais)|[4] [6] [8] [12] [16] [20] [23] [24] [29] [30]|
|[Falta de Autenticação Forte](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-autentica%C3%A7%C3%A3o-forte)   |[4] [5] [9] [10] [21] [23] [25] [28] [29] [30] [33] [35] [37]|
|[Falta de Senha Forte](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-senha-forte) |[4] [18] [23]|
|[Falta de Suporte Técnico](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-suporte-t%C3%A9cnico)  |[10]|
|[Falta de Protocolos de Comunicação Seguros](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falta-de-protocolos-de-comunica%C3%A7%C3%A3o-seguros) |[5] [19] [22] [24] [25] [31]|
|[Baixo Poder Computacional](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#baixo-poder-computacional)|[6] [9] [10] [11] [12] [16] [24] [25] [28] [30] [33] [37]|
|[Baixo Alcance de Transmissão de Dados](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#baixo-alcance-de-transmiss%C3%A3o-de-dados)|[9] [35]|
|[Código de Baixa Qualidade](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#c%C3%B3digo-de-baixa-qualidade)|[9]|
|[Código Malicioso no Aplicativo](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#c%C3%B3digo-malicioso-no-aplicativo)|[24] [26] [38]|
|[Injeção de Código Malicioso](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#inje%C3%A7%C3%A3o-de-c%C3%B3digo-malicioso)|[8] [24] [29] [33] [34] [35]|
|[Não Repúdio](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#n%C3%A3o-rep%C3%BAdio)|[2] [19] [21] [24]|
|[Obtenção de Acesso ao Console](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#obten%C3%A7%C3%A3o-de-acesso-ao-console)  |[7] [12] [20] [24] [35] [39]|
|[Superfície de Ataque Excessivamente Grande](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#superf%C3%ADcie-de-ataque-excessivamente-grande)|[41]|
|[Circunstâncias Pessoais e Sociais](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#circunst%C3%A2ncias-pessoais-e-sociais)|[10] [17] [19] [28] [39]|
|[Phishing](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#phishing)|[6] [12] [18] [23] [24] [33] [34] [36] [38] [39]|
|[Dano Físico](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#dano-f%C3%ADsico) |[12] [16] [17] [24] [33] [39]|
|[Propriedades Físicas do Sistema de Energia](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#propriedades-f%C3%ADsicas-do-sistema-de-energia)|[22] [36]|
|[Violação Física](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#viola%C3%A7%C3%A3o-f%C3%ADsica) |[5] [7] [8] [17] [19] [20] [23] [24] [25] [33] [34] [36] [39]|
|[Privação do Sono](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#priva%C3%A7%C3%A3o-do-sono)|[6] [8] [12] [17] [24] [31] [33] [37]|
|[Engenharia Social](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#engenharia-social)|[5] [6] [7] [19] [33] [39]|
|[Falsificação de Sinal](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#falsifica%C3%A7%C3%A3o-de-sinal)|[8] [11] [32]|
|[Injeções de SQL](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#inje%C3%A7%C3%B5es-de-sql)|[6] [17] [18] [24] [32] [33]|
|[Sistemas de Baixo Custo](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#sistemas-de-baixo-custo)|[24]|
|[Clonagem de Etiqueta](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#clonagem-de-etiqueta)|[35] [38]|
|[Acesso Não Autorizado](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#acesso-n%C3%A3o-autorizado) |[2] [7] [8] [11] [14] [19] [21] [24] [25] [27] [28] [29] [30] [32] [33] [37] [38] [39]|
|[Acesso Físico Não Protegido](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#acesso-f%C3%ADsico-n%C3%A3o-protegido)|[4] [6] [7] [11] [12] [16] [23] [24] [33] [35] [38] [39]|
|[Rede Insegura](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#rede-insegura) |[5] [18] [23]|
|[Aquisição de Dispositivo Não Confiável](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#aquisi%C3%A7%C3%A3o-de-dispositivo-n%C3%A3o-confi%C3%A1vel)|[5]|
|[Portas Não Utilizadas Habilitadas](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#portas-n%C3%A3o-utilizadas-habilitadas)|[3] [7] [15] [18] [23]|
|[Enumeração de Nomes de Usuário](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#enumera%C3%A7%C3%A3o-de-nomes-de-usu%C3%A1rio)|[40]|
[Postura de Segurança do Fornecedor](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#postura-de-seguran%C3%A7a-do-fornecedor)   |[5]|
|[Controle de Acesso Fraco](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#controle-de-acesso-fraco) |[4] [5] [18] [21] [23] [25] [27] [28] [29] [30] [35] [37] [38]|
|[Fraca/Falta de Criptografia na Comunicação](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#fracafalta-de-criptografia-na-comunica%C3%A7%C3%A3o) |[1] [2] [5] [14] [18] [19] [26] [27] [29] [30] [31] [37] [39]|
|[Fraca/Falta de Criptografia na Aplicação](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#fracafalta-de-criptografia-na-aplica%C3%A7%C3%A3o) |[11] [27]|
|[Fraca/Falta de Criptografia nos Dispositivos](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#fracafalta-de-criptografia-nos-dispositivos) |[5] [10] [25] [27] [29] [30] [31] [36] [38]|
|[Desautenticação de Wi-Fi](https://github.com/Clintonhud/Vulnerabilidades/wiki/2.-Descri%C3%A7%C3%B5es#desautentica%C3%A7%C3%A3o-de-wi-fi)|[19]|