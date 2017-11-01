# Objetivos e Resultados Esperados

Pretende-se com este trabalho estudar a os mecanismos mais comuns que levam à perda de dados nas organizações, os intervenientes, ou seja quem contribui para que tal aconteça, e alguns dos mecanismos que levam à perda (ou “exfiltração”) de informação numa organização.

O desconhecimento, a falta de sensibilização, negligência, falta de medidas de controlo (políticas) ou atos criminosos tornam fácil, muitas vezes, a perda de informação das organizações que, não menos vezes, não têm como os recuperar. 

Com a aplicação do novo Regulamento Geral de Proteção de Dados (R.G.P.D.) a 25 de Maio de 2018, dependendo do tipo de dados roubados (ou “exfiltrados”), além da perda dessa informação, poderá haver lugar a coimas que ascendem a 20 M€ ou 4% do total global de faturação do ano transato.

É igualmente objetivo deste trabalho, identificar e elaborar um conjunto de políticas que permitam reduzir o risco e mitigar os riscos identificados.

Uma lista prévia e não exaustiva de mecanismos e técnicas usadas para roubo ou “exfiltração” de dados, é:
- Utilização de serviços Cloud (email, armazenamento online);
- Utilização de VPN sem políticas bem definidas, limitadas e monitorizadas;
- Possibilidade de “Bring Your Own Device” sem políticas de gestão de dispositivos e/ou controlo de acessos;
- Exfiltração de dados através de Remote Access Trojan (RAT);
- Ransomware;
- Roubo de Identidade / Spear-phishing;
- Exfiltração via DNS (Tunneling, DNSMessenger, etc)
- UDP Port Knocking;


Plano de Trabalho

- Análise de literatura de Cibersegurança e Ciberdefesa sob o ponto de vista do proprietário de dados,
detentor de Propriedade Intelectual, ou informação da Organização.
- Identificar riscos inerentes à necessidade de proteção de dados; dados em trânsito e dados em repouso;
- Complementar a identificação de riscos com explicação técnica e paralelismo com situações reais e/ou vulnerabilidades conhecidas para fundamentação e esclarecimento;
- Elaboração de políticas de controlo e mitigação dos riscos identificados;
- Redação e revisão do relatório.
- Outros aspetos considerados relevantes durante a realização do trabalho.

#############################################################################


A problemática da extração de dados organizacionais
Atores, motivações técnicas e soluções


estudar a os mecanismos mais comuns que levam à perda de dados nas organizações, os intervenientes, ou seja quem contribui para que tal aconteça, e alguns dos mecanismos que levam à perda (ou “exfiltração”) de informação numa organização.

O desconhecimento, a falta de sensibilização, negligência, falta de medidas de controlo (políticas) ou atos criminosos tornam fácil, muitas vezes, a perda de informação das organizações que, não menos vezes, não têm como os recuperar.

É igualmente objetivo deste trabalho, identificar e elaborar um conjunto de políticas que permitam reduzir o risco e mitigar os riscos identificados.


Uma lista prévia e não exaustiva de mecanismos e técnicas usadas para roubo ou “exfiltração” de dados, é:
- Utilização de serviços Cloud (email, armazenamento online);
- Utilização de VPN sem políticas bem definidas, limitadas e monitorizadas;
- Possibilidade de “Bring Your Own Device” sem políticas de gestão de dispositivos e/ou controlo de acessos;
- Exfiltração de dados através de Remote Access Trojan (RAT);
- Ransomware;
- Roubo de Identidade / Spear-phishing;
- Exfiltração via DNS (Tunneling, DNSMessenger, etc)
- UDP Port Knocking;











# Introdução

A transformação digital a que vamos assistindo tanto na esfera particular como ao nível das organizações, só será bem sucedida quando os dados forem tratados como um recurso crítico, tal como já acontece com qualquer outro ativo seja ele um imóvel ou a frota automóvel. Os dados em si próprios (não tratados) requerem contexto e tratamento para gerar informação ou conhecimento. De forma análoga, podemos comparar os dados a pó de ouro - algo muito valioso, disperso por todo o lado. Cada partícula de pouco ou nada serve individualmente; no entanto, quando agregada e contextualizada, o seu valor torna-se relevante. Ou seja, para obter uma peça de joalheria é necessário agregar as partículas de ouro (dados), trabalhá-las e dar-lhes forma com vista a obter informação, conhecimento ou propriedade intelectual para a organização.
Os grandes inovadores mundiais como a Google, Facebook ou a Amazon já mostraram há bastante tempo que no ambiente Business to Consumer (B2C), os modelos de negócio clássicos podem ser totalmente refeitos. Com efeito, não há grande diferença entre negócios B2C e Business-to-Business (B2B). A rapidez dos mercados, a volatilidade dos requisitos, as exigências de gestão Just In Time (satisfação de pedidos na hora) com empresas a ligar-se entre si vertical ou horizontalmente recorrendo a plataformas de troca de informação em ambos os sentidos, precisam de garantir uma gestão de dados fidedignos, fluída, sem entraves e sempre disponível. Esta capacidade é de caráter estratégico na abertura de portas para a exploração de dados, processos produtivos, sistemas de apoio à decisão e auto-aprendizagem de parte a parte.




# O valor dos dados



What’s Your Data Worth? 
http://sloanreview.mit.edu/article/whats-your-data-worth/



calcular o valor economico de dados não é tarefa fácil tendo em conta que:
- os dados não têm um valor fixo inato, especialmente quando comparando com recursos tradicionais (computadores, automóveis, etc.) e
- recorrendo a práticas contabilísticas tradicionais não é possível aferir o potencial valor financeiro e económico de ativos de dados.

À luz destes factos, conclui-se que o mesmo dado pode ser explorado de diferentes formas, consoante a capacidade ou a vontade de quem os detém.
Por este motivo, o valor dos dados é calculado tendo em conta a espetativa de capitalização futura dos mesmos o que, por sua vez depende da capacidade, vontade e objetivo do seu detendor.

Embora haja posições que defendam que os dados são o novo petróleo considerando-os uma "commodity", esta avaliação pode não contemplar as características intríssecas dos dados e portanto não parece ser a mais correta.
Uma "commodity" é um recurso igual em cada unidade produzida com valor "standard" em qualquer parte do mundo, à imagem do que acontece com cada barril de petróleo - são todos iguais, indistinguíveis entre si e um valor cotado em bolsa.
Pelo contrário, os dados não têm uma composição química fixa e não são indistinguíveis entre si. Com efeito, os dados assemelham-se mais a um código genético no sentido em que o código genético define quem somos e todos somos diferentes.

Cada dado pessoal - cada trasação de compra, comentário on-line, públicação nas redes sociais, chamadas telefónica, transação de cartão de crédito, dado do relógio inteligente, consulta médica, pesquisa na internet, etc. - compreende outra vertente 
do comportamento genético de cada um, que permite identificar tendências, propensões, interesses, paixões, associações ou afiliações. Enfim, cada dado enquadrado em determinado contexto, permite deduzir informação que não imaginamos à partida.

Nem só os dados simples ou crus permitem obter conhecimento adicional sobre determinado comportamento.
Os metadados associados aos dados de transações e envolvimento são uma fonte de informação rica em conhecimento sobre o nosso comportamento.
Na FIGURA #### está representado um Tweet que, no limite, pode conter 140 caracteres. Este limite é largamente ultrapassado quando quando começamos a agregar ao tweet todos os metadados necessários para o compreender a mensagem no seu contexto.




(FIGURA Fonte: https://infocus.emc.com/wp-content/uploads/2017/04/Tweet-768x929.png)
(ARTIGO Fonte: https://infocus.emc.com/william_schmarzo/economic-value-data-challenges/)



Valor económico dos dados

O desafio da utilização dos princípios de avaliação contabilísticos para determinar o valor económico dos dados é que do ponto de vista contabilístico é utilizado o princípio retrospetivo do negócio para determinar o valor dos bens.
Ou seja, contabilisticamente o valor dos bens é determinado com base no valor que a organizaçõa pagou pela aquisição. 
Para os dados é necessário inverter esta abordagem. É necessário utilizar uma visão de futuro para determinar o valor economico dos dados.
O seu valor deve ser calculado tendo em conta os benefícios que se espera venham a agregar à organização sob as mais diversas perspetivas, quer na otimização de processos de negócio, abertura de novas oportunidades de negócio, redução de riscos de falta de conformidade ou segurança.

A capacidade de definição do valor dos dados é uma atividade que deverá passar a ter uma expressão cada vez maior nas organizações uma vez que com as exigências de mercado e legais, a necessidade de transferência de risco para seguradoras começará a ser necessária para um número crescente de organizações.


Accounting Perspective 	Data Science Perspective
Historical valuation based upon knowing what has happened 	Predictive valuation based upon knowing what is likely to happen and what action one should take
Value determination based upon what the organization paid for the asset in the past 	Value determination based upon how the organization will monetization the asset in the future
Valuations are known with 100% confidence based upon what was paid for the asset 	Valuations are based on probabilities with confidence levels dependent upon how the asset will be used and monetized
Value determination based upon acquisition costs (“value in acquisition”) 	Value determination in use based upon how the data will be used (“value in use”)

Table 1:  Accounting versus Data Science Perspectives


This “value in use” perspective traces its roots to Adam Smith, the pioneer of modern economics. In his book “Wealth of Nations,” Adam Smith[3] defined capital as “that part of a man’s stock which provides him a revenue stream.” Adam Smith’s concept of “revenue streams” is consistent with the data science approach looking to leverage data and analytics to create “value in use”.

We have ready examples of how other organizations determine the economic value of assets based upon “value in use” starting with my favorite data science book – Moneyball.  Moneyball describes a strategy of leveraging data and analytics (sabermetrics) to determine how valuable a player might be in the future. One of the biggest challenges for sports teams is to determine a player’s future value since player salaries and salary cap management are the biggest management challenges in sports management. Consequently, data science provides the necessary forward-looking, predictive perspective to make those “future value” decisions.

Sports organizations can not accurately make the economic determination of a player’s value based entirely on their past stats. To address this challenge, basketball created Real Plus-Minus (RPM)[4]. Real Plus-Minus is a predictive metric (score) that is designed to predict how well a player will perform in the future.


Economic Value of Data Summary

Data is an asset that can’t be treated like a commodity because:

    Every piece of data is different and provides unique value based upon the context (metadata) of that data, and
    Traditional retrospective (accounting) methods of determining EvD won’t work because the intrinsic value of the data is not what one paid to acquire the data, but the value is in how that data will be used to create monetization opportunities (“data in use”).

To exploit the economic value of data, organizations need to transition the conversation from an accounting perspective (of what has happened) to a data science perspective (on what is likely to happen) on their data assets. Once you reframe the conversation, the EvD calculation becomes more manageable, more understandable and ultimately more actionable.


With the perception that security has no financial returns, coupled with the opinion that "nobody can stop the hackers, so why even bother," what can actually be done to get businesses to have an actual focus on security. The only "security" I see is mainly protection from "jailbreaking," so legal owners of a product can't use or upgrade their devices. True security from other attack vectors are all but ignored. In fact, I have seen some development environments where someone doing anything about security would likely get the developer fired because it took time away from coding features dictated by marketing. I've seen environments where all code ran as root or System just because if the developers gave thought to any permission model at all, they would be tossed, and replaced by other developers who didn't care to "waste" their time on stuff like that.



Seguradoras
https://hbr.org/2016/09/do-you-know-what-your-companys-data-is-worth


# Atores
Abordagem dos maiores riscos inerentes à proteção de dados existentes no contexto da organização, complementando com as obrigações legais acentuadas pelo novo RGPD


Fontes:
https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=0ahUKEwjF49n8o5PWAhWCb1AKHbHXBHkQFghHMAM&url=https%3A%2F%2Fwww.tripwire.com%2Fstate-of-security%2Fsecurity-data-protection%2Finsider-threats-main-security-threat-2017%2F&usg=AFQjCNHWwetP7R8Z3eCz84ye2NqCCVOGmw

The fraud report how fake users impact business
https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=6&cad=rja&uact=8&ved=0ahUKEwjF49n8o5PWAhWCb1AKHbHXBHkQFghXMAU&url=https%3A%2F%2Fwww.telesign.com%2Fwp-content%2Fuploads%2F2015%2F11%2FTeleSign-Fraud-Report-How-Fake-Users-Impact-Business.pdf&usg=AFQjCNHFylrqmB-HucNsJU9FmScqRmq5Nw

evaluated understandings of threat actor behavior changes
https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&cad=rja&uact=8&ved=0ahUKEwjF49n8o5PWAhWCb1AKHbHXBHkQFgheMAY&url=https%3A%2F%2Fwww.a10networks.com%2Fsites%2Fdefault%2Ffiles%2FA10-EB-14106-EN.pdf&usg=AFQjCNGD11stu2kAC5BzblTJbaPz7xeqCw

State-sponsored actors are a major threat to organizational 
https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=11&cad=rja&uact=8&ved=0ahUKEwiAwcLQpJPWAhWFLlAKHe15B8c4ChAWCC8wAA&url=http%3A%2F%2Fwww.countertack.com%2Fpress-releases%2Fcountertack-mcsi-and-ponemon-institute-study-reveals-growing-number-of-nation-state-cyber-attack&usg=AFQjCNH7FC3eDhyHCDdNkqbkjm9th_vKmg



É fácil perceber que dados, informação ou inteligência são úteis para mútiplos fins. Individuos ou empresas podem ter muito a ganhar ou perder
com o conhecimento ou a divulgação de informação a terceiros, sejam estes adversáros, concorrentes ou à primeira vista, indiferentes.

Ainda é muito comum ouvir-se alguém desprezar o valor da informação que possui, seja ela pessoal ou corporativa. A desvalorização do valor da 
informação, mesmo por individuos, é o ponto de partida da segurança da informação. 

De facto, os dados, pessoais ou corporativos, podem efetivamente ter um valor reduzido quando vistos avulso ou sem qualquer informação adicional
ou contexto. No entanto, a perceção do valor de dados ou informação é cada vez mais fácil de identificar potenciais benefícios 




## Externos
Abordar a possibilidade de riscos externos passarem a internos “slatando” as proteções existentes



## Internos

Human Error Called Weakest Link in Data Security 


Human Error Called Weakest Link in Data Security 
Article published on March 1, 2010
By Luisa Beltran 

The weakest link in companies’ data security systems, it turns out, is human error.

Either directly or indirectly, human oversight and carelessness can result in significant data breaches. It can be as simple as sending a client’s personal data to the wrong address or the theft of an unattended laptop, loaded with sensitive information. That’s according to industry executives who discussed data security at the National Investment Company Service Association's annual conference earlier this month.

“Humans will always be a factor,” says Ray Soriano, a director with Deloitte & Touche's security and privacy services unit, who was a member of a panel that discussed data security. “You can have all the greatest bells and whistles, but you will still have to be cognizant of the human factor. Most people will still have to be educated on appropriate controls and the use of technology.”

“The majority of human error is unintentional,” says Michael McVoy, a U.S. Bancorp executive VP and chief compliance officer, who also spoke on the NICSA panel. “It’s negligence. Someone is supposed to send something securely, or encrypted, and fails to do so. Or they forget to do something.”

Human error emerged as the greatest weakness of an organization, according to a Deloitte Touche Tohmatsu global financial services security survey that was issued in November 2009. Deloitte asked executives of global banks, insurance and financial services firms about their security concerns. A large majority, 86%, of executives cited human error as the root cause of information system failures in 2008. This is up from 2007, when human error was cited by 79% of executives.

Technology risk appears to be receding. Only 63% of executives – down from 73% in 2007 – said technology risk was a weakness. “Unless robots replace the human workforce (unlikely in the lifetime of anyone reading this report), then human error is an issue that companies will continue to deal with,” the Deloitte survey says.

“Most privacy problems occur because of human error,” said Ed Moore, Fidelity's senior VP of IPG Risk & Compliance, during the NICSA panel.

Given the sensitive nature of the data, financial services firms are especially sensitive to potential security breaches. That was clearly illustrated recently when it was discovered that Newton, Mass.-based Upromise, which is owned by Sallie Mae, was tracking and sharing the personal information of its rewards program members with third parties in a manner that exposed them to identity theft. A Turbosaver toolbar, which Upromise directed users to install, was transmitting the personal data it collected on its members – which could include Social Security numbers, credit card numbers, and expiration dates – to Compete Inc., a Web analytics firm that provides digital intelligence to other companies.

Upromise also sent the information over in “clear text” and did not encrypt it or protect it in any other way against hackers who might have been listening in on the transmission.

McVoy says that human error likely contributed to the Turbosaver toolbar sending personal information. Upromise likely didn’t realize that, when users downloaded the toolbar, the information could be hijacked or stolen quite easily. “I doubt any of this was malicious but a result of people just not thinking how vulnerable this information is,” he says.

However, Ray Dickenson, chief technology officer at Authentium, a security software company, doesn’t believe it was human error. The person who designed and built the Turbosaver system had to have known the kinds of information they were collecting. “Whether they truly intended to collect it and monetize it, we’ll never know,” he says.

Upromise licensed the Turbosaver technology from Compete, says Debbie Hohler, a Upromise spokeswoman. “It was Compete’s software that was the problem,” she says. “As soon as we found out about the issue we immediately took steps to resolve it.”

“As far as we know, no data was inappropriately used and compromised,” Hohler added.

To stop human error, or prevent it as much as possible, McVoy recommends that firms put appropriate controls in place. He recommends having layers of review installed to catch issues before they become problems. This can be as simple as a supervisor reviewing the work of an employee or putting in place technical systems to detect intrusions and send an alert to a system administrator. McVoy also recommends training and educating all staff so they understand privacy and confidentiality, while also helping to look out for any potential breaches of data.

While many organizations use encryption, Deloitte’s Soriano believes there are opportunities to use it more often and more effectively. Information may not be considered sensitive in certain instances, but once more data is added, it could become sensitive, he says. For example, someone inside a company sends information internally, using e-mail, to another person in the organization. Financial data about the company is added to the message. “This could be deemed more confidential, and you don’t want it getting out to competitors,” Soriano says.

Soriano says companies have to investigate what sorts of encryption they want to apply. “The day of 56-bit encryption is no longer sound,” he says. “They have to look at higher levels of encryption, which can include AES or greater than RSA-1024 bit-type encryption.”

Everyone in a company, from the CIO down to entry-level staff, needs to understand the value of sensitive data, Dickenson says. “They have to understand that someone might want that data,” he says.

“There are criminals out looking for any potential weakness, and they will capitalize on it,” McVoy says.



# Motivações
 (cartões de crédito, resgate (rgpd pode potenciar pelas elevadas multas))



# Técnicas





# Soluções





Segurança da Informação

Princípios de segurança do dia-a-dia - pessoais e profissionais

Tendo em conta a clareza que se pretende, convém identificar o que significa a segurança da informação.
A segurança da informação é definida por três atributos sendo que a violação de qualquer um deles representa 

De que forma podemos então proteger-nos de todas as ameaças a que estamos sujeitos hoje em dia?
Conforme já constatamos as ameaças são múltiplas e não se restringem à utilização de mecanismos convencionais, específicos ou bem identificados.
Para nos protegermos, os cuidados com a segurança devem ser holísticos e com um forte enfoque no denominador comum e também o elo mais fraco - o ser humano,
cada um de nós.

Cam base nesta premissa, a segurança deve ser trabalhada por cada um como parte integrante do seu dia-a-dia, quer no universo pessoal, quer profissional.
Os aspetos básicos de segurança contra ataques de TI quer no âmbito pessoal como profissional. Quais os nossos pontos fracos? Como podemos proteger-nos?
Em seguida são propostos os pontos chave para uma postura mais segura.


Hoje em dia praticamente todo é registado eletronicamente




Basic protection against IT attacks at the workplace and at home - What makes us vulnerable – what protects us? Ten IT Security Principles supporting Bosch employees worldwide in their daily work
Currently, almost all data is stored electronically, mostly on virtual platforms that are connected to the Internet. We use electronic communication channels such as e-mail, SMS or chats, and we use our smartphones, for instance, to check with a furniture store whether the shelf that we want is available online at a cheaper cost. The information is available for us to grab easily and quickly. Unfortunaltely, that means the information is also availabte to criminals intent on stealing data




Por este motivo, é importante que qualquer organização se capacite da necessidade de ter alguém (departamento internos ou externo), de prefeência com autonimia para tratar da segurança dos sistemas de informação, 


 CI/IS is committed to protecting Bosch IT, and besides organizing a number of awareness creation events for all Bosch employees, it has established IT Security Principles. Oliver Schmitt, Lead Architect - IT Security at CI/ISS and working for IT security at Bosch for more than seven years, explains why we absolutely need to apply these principles, even at home.

Why were the IT security principles introduced at Bosch?

"As a successful and innovative high-tech corporation, Bosch is time and again, a popular target for attacks. Therefore, we must protect our ideas, researches and developments. Almost all data is electronically stored. It is no longer enough to place the documents in a safe to protect them from being stolen or manipulated. Today, we need to make the electronic systems so secure that they can withstand thousands of external attacks every month" says Oliver Schmitt.

The idea for the security principles emerged as part of the IT security concept in early 2013. These principles are widely accepted in the industry and are established principles of IT security. The rules of conduct are general in nature, easy to understand, and applicable to all users, from end- users to developers of complex IT solutions.



If the entire CI/IS division is already engaged in the issue of IT security, then why do I, as a user, even need to bother about it?

"The attacker always concentrates on the weakest point in a system. So, it really does not help to protect individual areas with all the available means, if another area is neglected. Every program, every network and every user is a potential attack vector. So, 250,000 active users for Bosch means 250,000 potential attack vectors. A consistently high level of security can only be achieved if the users know the risks and adjust their actions accordingly.

"What specific effect does the introduction of the security principles have on me, as an end-user?

There are some security measures which you, as an end-user, will be able to sense and influence. For example, it is possible to control administrative privileges on computers. This can be important because the operation of a computer with full admin rights presents a high security risk. A virus which is lodged in a device automatically inherits all the rights of the end-user and with that, in the worst case, even the administration rights. By and large you will not actively feel the effects of the security principles. Rather, we want to impart better awareness to the users on how important the application of this guideline is. This means, it depends primarily on you yourself to put the contents into practice and to support.

And how can I implement these principles in my daily work?

Este princípios são apenas uma extensão daquilo que já fazemos quanse sem pensar 

Carry forward your safety behaviors in everyday life to IT. A very simple example: just as you lock the front door when you leave your house, also lock your computer when you leave the workplace.

Can I also apply these principles at home?

Yes, absolutely! Since these are generally accepted fundamental principles, they are also applicable in the private sphere. It is precisely here that security problems often arise due to disregard of these principles. Starting in July, we will be explaining one principle every month in a series of articles on the IT security principles and give readers tips on how these principles can be applied at home.

A título de exemplo, o tema dos smartphones: quantas mais aplicações forem instaladas, mais portas ficam abertas a potenciais atacantes. Um atacante pode ter acesso ao dispositivo com muito pouco esforço e por exemplo, usar o microfone de forma camuflada ou, por exemplo, ler os emails.
Por este motivo deve haver um controlo estreito das aplicações que efetivamente são necessárias e remover as que não usa há mais tempo.Caso venha aprecisar da aplicação
mais tarde, o melhor é reinstalá-la nesse momento.


##################################### 10 princípios de segurança

## A segurança é um requisito do sistema tal como o desempenho, capacidade, custo, etc. Desta forma, pode ser necessário preterir algum requisito de segurança em favor de outros.



# Consequência e governação
Regulamentos claros e rigorosos, sem exceção

Cada colaborador é responsável pela segurança de TI, independentemente da função que desempenhe.
Segurança acima de custo, recurso ou urgência;
Um elo fraco na cadeia pode por em causa toda a organização.

# mbito ambrangente
A segurança de TI é única. A sua efetividade depende de todos os sistemas, sem exceções. Qualquer atacante também não fará distinções.
A padronização facilita a gestão e proteção de sistemas, porque a segurança de TI é importante em qualquer área da organização.


### Abordagem baseadda no risco
Classificação da informação, requisitos e sistemas

Classificação e análise de risco de todos os sistemas de forma a assegurar segurança de TI adeuada a todos (utilizadores, dispositivos, etc.)
Assumindo a existência de uma baseline de segurança para todos os sistemas, definir extensões de segurança para requisitos de segurança mais elevados.


### Simples e direta
Segurança desde a conceção, sem complexidade

Simplificação  pela standardização, porque reutilizar coisas comuns é mais fácil do que "reinventar a roda"
Mais simples significa que menos possibilidades de erro (mais fácil para reparar, perceber, modelar, configurar, implementar, usar)
A segurança é parte integrante do ciclo de desenvolvimento de TI

 
### Revisão de Segurança, Controlo e Auditoria

Relatórios de segurança a diferentes níveis, acompanhamento de responsabilidades e medidas
Identificar e resolver pontos fracos ao nível de aspetos técnicos, físicos e administrativos 


### Defesa em profundidade
Segurança de TI a vários níveis

Não assentar a segurança de TI num único nivel de segurança, usar multiplas estratégias
Ter em consideração que uma determinada camada de segurança pode ser suprimida por potenciais atacantes.


### Reduzir a superfície de ataque
Caso não use, remova ou desative

Desligue funcionalidades desnecessárias e corrija vulnerabilidades conhecidas
Realizar a manutenção de aplicações e aplicar correções (patches) ao software permite elevar o nível de segurança
Uma menor superfície de ataque equivale a menor possibilidade de ataque.


Princípio do menor privilégio
Reduzir o potencial de impacto de um ataque bem sucedido
- usar regularmente os privilégios estritamente necessários para utilizadores, serviços, sistemas, etc...
- privilégios elevados possibilitam um maior impacto em caso de ataques com sucesso.

Garantir a segurança do ela mais fraco
reduzir as portas de ligação e mantenha-se atento
- os ataques procuram normalmente o elo mais fraco (eles nunca tentam derrubar uma porta de entrada blindades quando a janela está aberta)
- conhecer a fortalecer os elos mais fracos;
- o nível de segurança global é tão elevado como o elo mais fraco


Controlar a porta de entrada
autenticação antecipada em cada ponto de acesso
- garantir autenticação e autorização tão cedo quanto possível



A Guide to Implementing the Top Ten Security Principles for Business
https://blog.securitycompass.com/are-you-following-the-top-ten-security-principles-for-business-9c28cf9ccd50

As técnicas específicas e muitas das escolhas tecnológicas para a implementação ou avaliação um sistema de gestão de segurança da informação variam obviamente consoante se trate de uma entidade governamental ou um pequeno fornecedor de serviços de saúde local.
No entanto, os objetivos de um programa estratégico de Segurança da Informação (InfoSec), a aplicação de modelos e estruturas, as melhores práticas centrais são essencialmente similares quer se trate de uma organização de 100 pessoas à procura da certificação ISO 27001 ou uma multi-nacional que tenta avaliar o risco de 10,000 pessoas.


É comum a sensação de que uma grande organização possui melhores práticas, mais recursos, é mais diligente e confiável no que respeita à 
segurança da informação do que uma congénere de pequena dimensão. As grandes organizações dispõem de equipas internas para a gestão tecnológia e 
de segurança 




Network Security and the SMB
https://www.sans.org/reading-room/whitepapers/bestprac/network-security-smb-1542

Investing in Information Security: A Case Study in Community Banking
https://www.giac.org/paper/gsec/32540/investing-information-security-case-study-community-banking/129308


References
WP2016 1-2 1 Annual Threat Landscape Report.pdf
Actionable Information for Security Incident Response.pdf
Privacy and Data Protection by Design.pdf

Protecting your organisation from data theft
Data Governance o real valor da Informação


# Proteção de dados

## Em repouso 


## Em trânsito

Redes cabladas, wireless, bluetooth, NFC
Dispositivos móveis

- Complementar a identificação de riscos com explicação técnica e paralelismo com situações reais e/ou vulnerabilidades conhecidas para fundamentação e esclarecimento;

# Medidas de Controlo

- Elaboração de políticas de controlo e mitigação dos riscos identificados;




# Resumo
Cada vez mais constatamos que as pessoas dão mais valor aos benefícios provenientes das novas  tecnologias do que aos problemas que potencialmente acarretam. Em parte, a sociedade não está preparada para dar a devida atenção aos problemas que advêm das novas tecnologias, por outro lado, a idéia de que “a minha informação” não tem qualquer interesse para quem quer que seja e por último, pelo facto das consequências serem toleráveis o suficiente para mudar a mentalidade e o comportamento de cada um e da sociedade sobre esta temática.
Conhecendo a dimensão e capacidade tecnológica e financeira da gigante Google, de quem uma quantidade muito significativa da população mundial usa serviços (direta ou indiretamente), facilmente conseguimos identificar o valor da “nossa” informação. Em 2013, o presidente Eric Schmidt e o diretor de idéias Jared Cohen publicaram o livro “The new digital age” onde se lê: se nos deixarem guardar todos os vossos dados, nós proporcionar-lhes-emos anúncios que vos sejam relevantes, serviços de pesquisa na internet, e-mail e muitos outros totalmente gratuitos. Trata-se de conveniência. Somos seres sociais e não há nada mais poderoso ou compensador do que comunicar com outras pessoas - o sucesso das redes sociais comprova-o.

	A nossa dependência da tecnologia, a sede de informação, em qualquer lugar, de tudo o que seja possível desde os nossos hábitos (deslocações, alimentação) ou comportamentos (atividade, descanso, etc.), atividades ou o estado da nossa habitação (monitorização, alarmistica, etc.), a par com os mecanismos de interligação em rede de “todas estas coisas” tem vindo a crescer muito mais rapidamente do que a nossa capacidade de as proteger e usar de forma consciente e segura. Já não nos podemos questionar se, mas sim quão mau será quando ocorrer uma violação de segurança ou roubo de informação?

	A solução tem que ser global, da sociedade como um todo, desde logo partindo dos estados com legislação e fiscalização adequada, nas pequenas e grandes empresas, da inclusão de formação adequada a cada nível de ensino desde os primeiros anos de escolaridade às universidades. 
	O maior problema é continuar a fomentar a apatia, o pensar que é um problema “dos outros”. A maior ameaça não é este ou aquele potencial atacante, seja ele um estado inimigo ou uma empresa concorrente. A maior ameaça é qualquer um que escolhe nada fazer porque considera que não um problema significativamente importante para resolver. Muitas organizações estão cientes das vulnerabilidades do seu modelo de negócio, dos seus sistemas, dos seus parceiros, etc. e mesmo conhecendo-os, nada fazem para as minimizar. Em certos casos será uma questão de falta de responsabilidade, noutros no entanto, é a questão da baixa probabilidade de virem a ser penalizados criminalmente pelo estado, clientes ou fornecedores juntamente com o facto das apólices poderem ter um custo substancialmente reduzido que justifique uma atitude que defenda a cibersegurança.

(Fonte: http://www.chicagotribune.com/bluesky/originals/ct-bsi-cwi-cybersecurity-20171019-story.html?lipi=urn%3Ali%3Apage%3Ad_flagship3_feed%3B8w7FSi1PRDSOeSe7OPN9%2Fg%3D%3D)





Introdução

	Para a sociedade digital e em rede em que vivemos, a definição de segurança da informação deveria ser ensinada desde o momento em que se aprende a ler e escrever.
Embora com os últimos avanços tecnológicos o problema tenha ganho outra dimensão, na verdade, os antigos egípcios já usavam códigos e cifras entre os hieróglifos, com vista a manter mensagens privadas dos olhos alheios. Na verdade, a segurança da informação é conseguida quando se garante a Confidencialidade, Integridade e a Disponibilidade da mesma. Se bem refletirmos, caso alguma destas três propriedades seja posta em causa, a informação deixa de estar segura. 



1. Atores

A identificação de potenciais interessados em prepeterar um qualquer ataque a sistemas e tecnologias de informação 
No que respeita à identificação de potenciais ameaças a uma organização podemos definir dois grandes grupos: atores internos e atores externos.
Como atores internos, assumem-se noralmente os colaboradores da própria organização ou parceiros que, de alguma forma, têm acesso autorizado a partir
do seu interior. "Do interior" entende-se que é um acesso feito a partir da área física interna da organização, quer através de acesso lógico a 
processos ou sistemas da organização apenas acesíveis a colaboradores ou parceiros com acesso autrizado à mesma.

Os atores externos são potenciais atacantes sem acesso direto aos recursos internos da organização (quer físico quer lógico) que, de uma posição física 
externa tentam chegar aos recursos internos.

Quando se coloca a necessidade de segurança em relação a deteminado recurso, o primeiro aspeto a endereçar e garantir deve ser sempre a segurança física.
A segurança física é o primeiro e mais importante nível de segurança a garantir. Sem segurança física não é possível esperar que nenhum tipo de segurança
lógica a possa substituir. 

Partindo deste princípio é fácil perceber que, internamente, é possível chegar ao objetivo de uma forma facilitada. Não só o acesso físico a recursos
fica mais facilitado como estão à partida garantidos pelo menos alguns acessos lógicos aos sistemas da organização, salas ou serviços disponibilizados internamente.

Se é verdade que, a partir do exterior da organização o acesso é, normalmente mais difícil, é muito comum verificar que recorrendo a diversas técnicas e 
metodologias, os atacantes tentam (normalmente com sucesso) ultrapassar os limites e proteções que os separam da sua posição externa, para o interior
da organização. Quando com sucesso, esta estratégia permite aceder aos recrusos pretendidos como estando no interior da empresa ou sendo tratado como um recurso da empresa.

Esta estratégia permite ultrapassar as dificuldades não só técnicas como de exploração de vulnerabilidades eventualmente existentes nos sistemas de proteção 
do perímetro da organização.
Por outro lado a própria definição de perímetrode perímetro mudou substancialmente nos últimos anos. Com a proliferação das políticas Bring Your Own Device (BYOD) e o acesso
a recursos disponíveis a partir de qualquer localização na Interneta partir de 
a rede organizacional 

(Fonte: https://digitalguardian.com/blog/insider-outsider-data-security-threats)


2. Motivações
Roubo ou interção de informação financeira com vista a intercetar pagamentos entre cliente/fornecedor em benefício dos atacantes;
Roubo de prorpiedade intelectual:
roubo de informações de negócio (carteira de clientes, tecnologia,
degredação da imagem da organização (disrupção da produção de bens ou possibilidade de operação normal de serviços prestados)





3. Técnicas



4. Soluções



Think Like an Attacker and Improve Your Defensive Strategy
(Fonte: https://www.cyberark.com/blog/category/security-and-risk/)

# Como é que as organizações testam os sistemas internos e externos de forma a prevenir ataques reais? 
A análise a ataques ocorridos em sistemas reais permite deduzir que as equipas de intrusão (Red Team) trabalham normalmente com objetivos definidos como o roubo de propriedade intelectual ou informação financeira.
Normalmente os testes de intrusão focam-se na pesquisa de vulnerabilidades tais como sistemas desatualizados na rede. Sendo esta uma vulnerabilidade importante a identificar, os atacantes mais avançados não agem normalmente desta forma.
Por norma as 



Practices that Make Your Organization Vulnerable to Cyber Attacks
https://www.cyberark.com/blog/13264-2/


O desenvolvimento tecnológico tem vindo a colocar uma grande pressão nas organizações e na sociedade em geral do século XXI. 
A interligação de pessoas e organizações, a dependência de sistemas críticos ou a falta de capacitação das pessoas têm vindo a aumentar exponencialmente  questões de segurança , que cresce a cada dia que passa e a cada nova aplicação e/ou funcionalidade tecnológica.
Na prática, muitos Chief Information Officer (CIO) e líderes de Tecnologias de Informação sénior ainda não estão devidamente enquadrados relativamente às necessida de desenvolvimento funções de segurança necessárias a curto e médio prazo.

(Fonte: https://www.information-management.com/opinion/5-things-organizations-do-that-makes-data-more-vulnerable)
Dado o crescente número e completidade de problemas de segurança que as organizações enfrentam hoje em dia é difícil que haja um dia em que a segurança venha a ser fácil.
No entanto há muitas organizações que estão a fazer com que seja mais difícil para a próprias protegerem-se contra ciber-ataues.

- por norma existem controlos de acesso ao nível individual de cada aplicação, no entanto se este controlos não estiverem integrados ao longo do ciclo de integração de dados, correm o risco de abrir grandes buracos de segurança.
a capacidade de facultar governança com significado é profundamente reduzida e o ciclo de gestão de meta informação é difícil de abordar, gerir e manter.

- Uma grande parte do investimento feito em cibersegurança tem como objetivo impedir os atacantes de passar o perímetros, a rede, o computador



O primeiro passo é sem dúvida aumentar a sensibilização, principalente de elementos com capacidade de decisão para que as medidas possam ser implementadas. Há diversas entidades que tentam fomentar o desenvolvimento e aplicação de medidas que permitam aumentar o nível de segurança de organizações e empresas.
Há várias fontes potenciais de informação válidas no que respeita à melhoria das capacidades de ciberdefesa de organizações e particulares.
Um bom exemplo é a publicação da SANS onde são descritos 20 controlos essenciais para a segurança da informação que permitem uma redução drástica do risco.

Admitindo que estes 20 controlos de segurança da informação possam ser demasiado auspiciosos para uma grande parte das pequenas e médias empresas, a implementação dos primeiros 5 controlos 
podem ser suficientes para reduzir cerca de 85% das ciber vulnerabilidades.


(Fonte: https://www.cisecurity.org/controls/)

1. Registo de dispositivos autorizados e não autorizados
2. Registo de software autorizado e nao autorizado
3. Configurações seguras de hardware e software
4. Avaliação contínua de vulnerabilidades e correção de software 
5. Controlo da utilização de privilégios administrativos

6. Monitorização, análise e Manutenção de registos de auditoria (Logs)
7. Proteção de email e navegador de Internet
8. Defesa contra malware
9. Controlo e limitação de portas de rede
10. Capacidade de recuperação de dados
11. Condifuração segura de dispositivos de rede.
12. Defesa perimétrica
13. Proteção de dados
14. Acesso controlado apenas à informação necessária
15. Controlo de acesso a redes sem fios
16. Monitorização e controlo de contas
17. Avaliação de capacidades de segurança e desenvolvimento de treino adequado para suprir lacunas
18. Segurança de Aplicações de Software
19. Gestão e Resposta a Incidentes
20. Testes de intrusão e exercícios de Red Team








# Conclusão

A cibersegurança é responsabilidade de todos. A idéia de que o empresário, gestor, chefe de equipa são responsáveis pela cibersegurança é, conforme foi abordado, uma idéia que não pode estar mais errada. Também não é expectável que haja uma qualquer tecnologia que permita garantir a segurança de dados ou pessoas. Acima de tudo é o comportamento de cada um que garante para a sua segurança - de forma transversal - ou em último lugar da sociedade em que vivemos, da qual fazemos parte e com quem interagimos direta ou indiretamente a cada momento. Tal como em qualquer outra área a necessidade de profissionais especializados na área da cibersegurança é um facto incontornável em qualquer organização, no entanto a idéia de que devem ou podem agir apenas e só por si próprios não pode estar mais errada. É necessário o envolvimento de todos para uma mudança de cultura relativamente à cibersegurança.
Uma boa segurança começa pela identificação do elo mais fraco nos sistemas organizacionais que é o ser Humano. Em qualquer contexto onde haja a presençã do ser humano, haverá sempre violações e falhas de segurança.
	Duas das maiores ameaças às organizações são as campanhas de malware e ataques de phishing. Tradicionalmente ambos são levados a cabo a partir de emails maliciosos que de uma forma muito subreptícia solicitam algum tipo de ação do utilizador como clicar em alguma coisa (link, ficheiro, etc.) ou o preenchimento de um formulário. Embora amplamente usados, têm ainda uma grande taxa de sucesso.
	Embora este tipo de ataque sejam concebidos para enganar, é ao colaborador que cabe realizar ou não a ação que permite aos atacantes aceder à rede ou informação que pretendem. É mais fácil recorrer a um ponto de contacto com acesso à rede e recursos internos da organização (colaborador), enganá-lo, levando-o a fazer algo que em condições normais não fizesse, do que investir em mecanismos de avaliação, identificação e exploração de vulnerabilidades da rede organizacional. 
Por este motivo é de extrema importância que todos os funcionários frequentem acções de formação genéricas sobre cibersegurança, assim como ações específicas relativamente às funções que desempenham. Um colaborador da área financeira precisará de conhecer com maior detalhe mecanismos usados e fraude fiscal ou comercial do que o colaborador de logística ou armazém. Cada vez mais são realizados testes na organização em tudo similares aos usados pelos agentes maliciosos. Desta forma pretende-se aferir a capacidade das pessoas na identificação de situações anómalas, fraudulentas, etc. e criar conhecimento e partilha de experiências que conduzam a uma maior e melhor consciência e capacidade de reação às mesmas. Obter garantias de segurança total é utópico, no entanto, ao longo do tempo a probabilidade de sucesso de um ataque baixa de forma considerável. De forma complementar às ações de formação, as organizações devem também ter ferramentas que permitam reduzir ao mínimo as consequências da exfiltração ou roubo de dados. 
Sendo uma matéria tão densa e demasiadamente envolvente - ubíqua - é importante que diretores, responsáveis de TI e segurança desenvolvam um discurso sincronizado e adequado ao nível da audiência que têm em mãos. Qualquer mensagem precisa de ser formulada de acordo com a audiência, caso contrário não chegará ao destino. Não faltam exemplos de formas de comunicação ou mensagens “quadradas” para toda a organização que na prática têm um sucesso muito reduzido ou mesmo inexistente em algumas áreas da organização. O tipo de linguagem, nomeadamente técnica, deve ser a menor possível de forma a não “afastar” colaboradores menos sensíveis a conceitos técnicos ou tecnológicos. Ao nível da gestão (CEO, CISO, etc.) as pessoas querem conhecer o efeito da cibersegurança na organização; nas linhas da frente e áreas operacionais, as pessoas querem conhecer os benefícios da cibersegurança no seu dia-a-dia.
Além de uma comunicação do impacto da segurança, as chefias devem ser realistas relativamente ao objetivo principal da estratégia de segurança. Na verdade, trata-se de diminuir o tempo de resposta a incidentes. Não é concebível crer que é possível impedir todo e qualquer tipo de ataque direcionado. No entanto, é possível trabalhar no sentido de reduzir significativamente o tempo de resposta a incidentes.
Há casos e que, sabendo que é impossível impedir todos os ataques, surge a dúvida sobre para quê investir em tecnologias e mecanismos preventivos. Uma possível analogia é, sabendo que há a vontade de assaltar uma casa, provavelmente será mesmo assaltada. Não significa no entanto que não sejam instaladas portas, janelas ou um sistema de alarme. Saber que alguém partiu uma janela dá tempo para agir de acordo com a necessidade. 
Tal como noutras áreas, as mudanças tecnológicas surgem a um ritmo muito acelerado pelo que as organizações devem manter-se atentas às práticas mais comuns m cada momento e trabalhar, alocando recursos, no sentido de investigar e mitigar novos tipos de ações ou metodologias - controlar o risco.
 
 
 
 
Uma frase para fechar este trabalho retirada da OSSTMM que é intemporal:
“A segurança não necessita durar para sempre; apenas mais do que tudo o resto que possa perceber que já não existe.”
Open Source Security Testing Methodology Manual
 
 
 
 
 
 

