## Apresentação
A infraestrutura da tecnologia da informação (TI) são os componentes necessários para acessar, operar e gerenciar ambientes corporativos de TI. Seus artefatos incluem hardware, software, componentes de rede, um sistema operacional (SO) e o armazenamento de dados, todos usados ​​para fornecer serviços e soluções de TI. Seus produtos estão disponíveis como aplicativos de software para download que são executados sobre os recursos de TI existentes — como armazenamento definido por software — ou como soluções online oferecidas por provedores de serviços - como infraestrutura como serviço (IaaS). Ainda, a infraestrutura de TI pode ser implantada em um sistema de computação em nuvem ou nas próprias instalações da organização.

Na infraestrutura tradicional, os componentes — como datacenters, armazenamento de dados e outros equipamentos — são todos gerenciados e de propriedade da empresa em suas próprias instalações. Por isso, ela geralmente costuma ser cara para operar e demanda grandes quantidades de hardware, como servidores, além de energia e espaço físico. Já a infraestrutura em nuvem descreve os componentes e recursos necessários para a computação em nuvem, como uma nuvem privada que utiliza recursos dedicados exclusivamente a você. Além disso, existem nuvens públicas, como da Alibaba, Amazon, Google, IBM ou Microsoft. Ao incorporar algum grau de portabilidade de carga de trabalho, orquestração e gerenciamento em várias nuvens, você pode criar uma nuvem híbrida.

Nesta Unidade de Aprendizagem, você verá as principais características de uma infraestrutura tradicional de tecnologia da informação (TI) e das infraestruturas baseadas em serviços e na computação em nuvem.

Bons estudos.

#### Ao final desta Unidade de Aprendizagem, você deve apresentar os seguintes aprendizados:

- Reconhecer as características básicas de uma infraestrutura de TI.
- Comparar a infraestrutura tradicional com a infraestrutura baseada em serviços e na computação em nuvem.
- Relacionar os riscos e benefícios proporcionados por uma infraestrutura de computação em nuvem.


## Desafio

A infraestrutura de TI de uma empresa consiste em um conjunto de hardware, software, processos, redes (dispositivos de comunicação) e usuários, todos trabalhando de forma integrada para que os sistemas de informação possam ser executados com velocidade e confiabilidade.

O projeto de uma infraestrutura de TI permite (ou limita) armazenar, proteger e gerir dados de modo que eles possam se tornar acessíveis, pesquisáveis, compartilháveis e acionáveis.

Considere que um grupo de cinco sócios com perfil altamente empreendedor pretende abrir uma empresa que atuará na venda direta de aparelhos celulares, smartphones e tablets. A matriz da empresa estará localizada na capital do estado e suas filiais distribuídas nas dez maiores cidades deste mesmo estado. Imagine, ainda, que você foi contratado pelo grupo de sócios para prestar uma consultoria e elaborar o planejamento da infraestrutura de TI da empresa a ser criada.

Então, mãos à obra! Tendo como base o conteúdo estudado nesta UA, construa um plano simplificado contendo as principais características da infraestrutura de TI que serão demandadas pela empresa. Na elaboração deste planejamento, considere os seguintes itens:  

- A empresa precisa saber o que será necessário investir em termos de hardware, software, redes e dispositivos de comunicação, bancos de dados e funcionários para gerir a informação. Elabore o seu planejamento identificando itens necessários para cada um desses cinco componentes.  
- Para ampliar o seu entendimento sobre a composição de uma infraestrutura de TI, realize pesquisas na internet sobre esses cinco componentes.  
- Seu plano deverá conter pelo menos três itens a serem investidos em cada um dos cinco componentes citados anteriormente.

####  ✅ Resposta ao desafio:

Planejamento estruturado para os cinco componentes fundamentais da infraestrutura.

1.Hardware
Os equipamentos físicos sustentam o atendimento nas lojas, o controle de estoque e a gestão administrativa na matriz.
Terminais de Ponto de Venda (PDV): Computadores desktop compactos ou all-in-one equipados com leitores de código de barras (essenciais para bipar o IMEI e o número de série dos aparelhos), gavetas de dinheiro, impressoras térmicas não fiscais e terminais TEF/pinpads nas 11 unidades.
Estações de Trabalho Administrativas: Notebooks corporativos para os cinco sócios, gerentes de loja e equipes administrativa/financeira da matriz, permitindo mobilidade e reuniões híbridas.
Infraestrutura de Energia e Servidores Locais: Nobreaks (UPS) de dupla conversão para proteger os caixas e equipamentos de rede contra quedas de energia, além de servidores locais leves (ou microservidores) na matriz e filiais para manter serviços críticos em cache caso a internet oscile.

2.Software
As aplicações conectam as pontas de venda ao back-office fiscal, contábil e comercial.
Sistema ERP (Enterprise Resource Planning): Plataforma integrada (preferencialmente em nuvem) para gestão centralizada de estoque (com rastreamento unitário por IMEI), compras, faturamento e fluxo de caixa entre matriz e filiais.
Sistema PDV (Frente de Caixa) e Emissor Fiscal: Software ágil para registro rápido de vendas, aplicação de descontos, emissão imediata de NFC-e (Nota Fiscal de Consumidor Eletrônica) e integração direta com meios de pagamento.
Suíte de Produtividade e Colaboração Corporativa: Ferramentas em nuvem (como Microsoft 365 ou Google Workspace) para e-mail corporativo com domínio próprio, edição compartilhada de planilhas, armazenamento de documentos e comunicação interna (chat e videoconferência) entre as 11 unidades.
Soluções de Segurança Cibernética: Antivírus/EDR gerenciado centralmente em todos os dispositivos e ferramentas de backup automatizado em nuvem.

3.Redes e Dispositivos de Comunicação
A conectividade garante que a venda feita em uma filial atualize instantaneamente o estoque visível para a matriz e demais lojas.
Links de Internet Redundantes: Contratação de dois provedores de internet distintos (link principal em fibra óptica e link secundário via rádio ou 5G corporativo) em cada loja e na matriz, garantindo continuidade operacional.
Roteadores Corporativos com Firewall UTM e VPN: Equipamentos de borda (como Fortinet, MikroTik ou Cisco) configurados para gerenciar o balanceamento de carga (failover automático), bloquear acessos indevidos e fechar túneis VPN seguros interligando as 10 filiais à matriz.
Switches Gerenciáveis e Access Points (Wi-Fi Corporativo): Switches Gigabit para interligar os caixas e computadores via cabo estruturado, somados a pontos de acesso Wi-Fi segmentados (uma rede isolada para operação interna/coletores de estoque e outra rede visitante para clientes testarem aparelhos na loja).

4.Bancos de Dados
O armazenamento estruturado transforma os registros diários em informações confiáveis para a tomada de decisão dos sócios.
Banco de Dados Relacional Transacional (OLTP): Sistema gerenciador de banco de dados (SGBD) robusto em nuvem (como PostgreSQL, SQL Server ou Oracle, geralmente embarcado na arquitetura do ERP) para processar simultaneamente as transações de venda, baixas de estoque e cadastros de clientes sem conflito de dados.
Repositório de Dados Analíticos (Data Warehouse / BI): Base estruturada separada da operação diária para consolidar históricos de vendas, margem por modelo de smartphone, giro de estoque por cidade e desempenho de vendedores, alimentando painéis de Business Intelligence.
Sistema de Backup e Replicação Geográfica: Rotinas automatizadas de cópias de segurança incrementais e snapshots do banco de dados armazenados em regiões distintas na nuvem, assegurando recuperação rápida contra falhas ou ataques de ransomware.

5.Funcionários para Gerir a Informação (Capital Humano de TI)
Para manter a operação funcionando em 11 endereços sem inflar a folha de pagamento inicial, recomenda-se uma estrutura enxuta e híbrida na matriz:
Coordenador / Analista de TI Sênior (Matriz): Profissional responsável pelo planejamento tecnológico, gestão de contratos com fornecedores (ERP, telecom e nuvem), segurança da informação e governança dos dados.
Analistas de Suporte Técnico / Help Desk (2 profissionais na Matriz): Equipe dedicada ao atendimento remoto de chamados das 10 filiais (problemas no PDV, impressoras fiscais, acessos ao sistema), com disponibilidade para deslocamento eventual ou acionamento de técnicos locais parceiros nas cidades do interior.
Analista de Sistemas e Dados / BI: Especialista focado na parametrização do ERP, integrações fiscais, manutenção dos bancos de dados e criação de relatórios gerenciais para apoiar as decisões estratégicas dos cinco sócios.


#### Sua atividade foi entregue com sucesso!
Confira abaixo os detalhes do seu envio. Uma cópia deste recibo também será enviada para o seu e-mail.

ID do envio: 23793675
Atividade enviada por: Diego Jefferson da Silva Rosa
Data e hora do envio: 14/12/26 - 18:50
Disciplina: Paradigmas de Programação [TTEC0038] (2026-2-TTEC0038-TRIMESTRAL-EAD0301T)
Tarefa: Desafio
Tentativa: 1 de 1


## Infográfico

A computação em nuvem é o ato de executar cargas de trabalho dentro de nuvens, que são ambientes de TI que abstraem, agrupam e compartilham recursos escalonáveis ​​em uma rede. Nem a computação em nuvem, nem as nuvens são tecnologias em si mesmas.

A computação em nuvem é um ato, ou seja, a função de executar uma carga de trabalho em uma nuvem. Nuvens são ambientes, ou seja, os locais onde os aplicativos são executados. Por fim, tecnologias são coisas: software e hardware usados ​​para construir e utilizar as nuvens.

Neste Infográfico, você observará infraestruturas baseadas na computação em nuvem.

![Descrição da imagem não disponível](https://statics-marketplace.plataforma.grupoa.education/sagah/f906005d-b101-44d7-8df9-97b0205a77b8/30e0eb2f-d960-43eb-a6a0-2c875ffaaef9.jpg)

​​​​​​​

## Conteúdo do Livro

A virtualização é uma abordagem que possibilitou o desenvolvimento de infraestruturas de TI mais flexíveis e com custos mais acessíveis, em especial para as pequenas e médias empresas. Apesar de possuir variadas conceituações, é importante que você conheça como é o seu funcionamento básico e quais são os principais tipos de virtualização utilizados atualmente.

Para isso, leia o capítulo Infraestrutura de TI e Sistemas de Suporte II, da obra Sistemas de Informação. Este livro serve de base teórica para a nossa Unidade de Aprendizagem.

Boa leitura.​​​​​​​​​​​​​​

![Descrição da imagem não disponível](https://statics-marketplace.plataforma.grupoa.education/sagah/8fa9cc24-963b-47a8-b232-3a42f3a7dc9a/5cfceaaf-0c96-47ff-bb82-57c24803ebd3.jpg)

​​​​​​​
## Dica do Professor

A computação em nuvem está ultrapassando rapidamente o sistema interno tradicional, como uma solução de TI confiável, escalonável e econômica. No entanto, muitas empresas constroem seus próprios data centers robustos, mantendo uma infraestrutura de TI tradicional por motivos de segurança e gerenciais.

Escolher um modelo de TI para o negócio é uma decisão muito importante, pois toda empresa necessita de um espaço de armazenamento seguro e protegido, onde dados e aplicativos possam ser facilmente acessados ​​e os custos operacionais sejam reduzidos ao mínimo.

Nesta Dica do Professor, você conhecerá as principais características de uma infraestrutura tradicional de TI e das infraestruturas baseadas em serviços e na computação em nuvem.


## Exercícios

#### Questão 1
Uma infraestrutura de TI bem estruturada apresenta quatro características fundamentais que devem ser analisadas pelos gestores no momento da tomada de decisão sobre como adquirir hardware, software, redes (dispositivos de comunicação) e banco de dados para a organização. Posto isso, marque a alternativa que apresenta essas quatro características:
Selecione a resposta:

a. Acessibilidade, adaptabilidade, dependência e gerenciabilidade.
b. Acessibilidade, adaptabilidade, dependência e mantenabilidade.
c. Acessibilidade, dependência, maleabilidade e mantenabilidade.
d. Adaptabilidade, assessoramento, dependência e gerenciabilidade.
e. Adaptabilidade, dependência, gerenciabilidade e recuperação.

✅ A alternativa correta é: A.

#### Questão 2
Cloud computing (computação em nuvem) é a capacidade de computação infinitamente disponível e flexível. A nuvem é tudo aquilo que está por trás da conexão. As preocupações com a largura de banda, espaço de armazenamento, poder de processamento, confiabilidade e segurança são postas de lado.

Sobre as características da computação em nuvem, analise as afirmações a seguir:

I. Self-service sob demanda é a característica da computação em nuvem que diz que o usuário pode adquirir unilateralmente recursos computacionais sem precisar de interação humana com os provedores de cada serviço.

II. A computação em nuvem precisa oferecer amplo acesso, ou seja, os recursos solicitados podem ser encontrados nas disponibilidades da rede e acessados por meio de qualquer mecanismo padronizado que permita o uso por plataformas do tipo thin.

III. Pooling de recursos em computação em nuvem diz que os usuários não precisam ter conhecimento da localização física dos recursos computacionais; eles podem estar em qualquer lugar; basta saber que esses recursos estão organizados em um pool para servir múltiplos usuários.

É correto o que se afirma em:
Selecione a resposta:
a. I e III.
b. I, II e III.
c. I.
d. I e II.
e. II e III.

✅ A alternativa correta é: B.

#### Questão 3
Os Sistemas de Gerenciamento de Banco de Dados (SGBD) – do inglês, Data Base Management System (DBMS) – em nuvem já são utilizados e têm ainda muito potencial para atrair clientes de diversos setores da economia, não mais se limitando a grandes corporações. Sobre os SGBDs em nuvem, avalie as asserções abaixo e a relação entre elas:

I. A metodologia de armazenamento SGBD em nuvem auxilia na redução de custos da organização. PORQUE
II. O SGBD em nuvem utiliza infraestrutura de Tecnologia da Informação e sistemas de terceiros.
A respeito dessas asserções, assinale a opção correta:
Selecione a resposta:
a. A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
b. As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa da I.​​​​​​​
c. As asserções I e II são proposições verdadeiras, e a II é uma justificativa da I.
d. As asserções são falsas.
e. A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.

✅ A alternativa correta é: C.

#### Questão 4
A computação em nuvem torna mais fácil o uso de serviços que, no passado, teriam sido classificados como software e seria necessária sua compra, instalação e manutenção em diversas máquinas individuais. Considerando os diversos modelos de fornecimento dos serviços na nuvem, marque a alternativa que apresenta a conceituação correta:
Selecione a resposta:

a. Comunicação como um serviço: neste modelo toda a comunicação da empresa é realizada automaticamente por dispositivos inteligentes localizados na nuvem.

b. Infraestrutura como um serviço: neste modelo o fornecedor do software é o responsável pela estrutura necessária para a disponibilização do sistema aos usuários.

c. Software como um serviço: neste modelo toda a infraestrutura é fornecida como um serviço, não apenas determinado software como um conjunto de aplicativos.

d. Telecomunicações como um serviço: neste modelo as ferramentas de desenvolvimento são disponibilizadas e compartilhadas em um ambiente na nuvem.

e. Tudo como um serviço: neste modelo a ideia é utilizar tudo como um serviço, englobando infraestrutura, plataforma, software, desenvolvimento e suporte.

✅ A alternativa correta é: E.

#### Questão 5
A computação em nuvem é uma inovação que efetivamente auxilia as empresas em termos de infraestrutura de TI. Entretanto, ela apresenta diversos riscos que devem ser considerados pelos gestores no momento da análise da viabilidade de sua adoção. Assim sendo, marque a alternativa que apresenta um risco vinculado diretamente com a computação em nuvem:
Selecione a resposta:
a. Danificação física do equipamento.
b. Indisponibilidade do servidor.
c. Pagamento de recursos na nuvem não utilizados pela empresa.
d. Queima de equipamentos da organização.
e. Vazamento de informações empresariais.

✅ A alternativa correta é: B.

## Na prática

A utilização de recursos da computação em nuvem já é uma realidade em muitas empresas brasileiras, inclusive naquelas consideradas de pequeno e médio porte. O desenvolvimento de aplicativos mais robustos integrados com infraestruturas de hardware mais poderosas, bem como a elaboração de interfaces gráficas mais amigáveis, são importantes fatores para que esta tecnologia receba, de fato, maior atenção por parte dos gestores.

![Descrição da imagem não disponível](https://statics-marketplace.plataforma.grupoa.education/sagah/1fb5fc83-5c31-4def-9e05-049c20c40d3a/dfa2e960-043f-46e7-af8e-5c8013626307.jpg)

​​​​​​​
## Saiba mais

Para ampliar o seu conhecimento a respeito desse assunto, veja abaixo as sugestões do professor:


Computação em nuvem: a segurança da informação em ambientes na nuvem em redes físicas
Veja este artigo, que aborda o tema cloud computing e segurança da informação em ambientes na nuvem em comparação às redes físicas.
[Mais](https://periodicos.ufes.br/bjpe/pt_BR/article/view/EO02_2016/pdf)


A contribuição da virtualização e a consolidação de servidores para redução de TCO
Acompanhe por meio deste artigo uma discussão acerca da importância das técnicas de virtualização e consolidação de servidores para sua otimização e melhor adequação.
[Mais](https://revista.fatectq.edu.br/interfacetecnologica/pt_BR/article/view/76/83)


Armazenamento e Gerenciamento de Informações
Inicie a sua leitura na página 229, a partir do tópico Virtualização de Armazenamento e finalize na página 240, com o tópico 10.5.2 Virtualização em nível de arquivo, que tem seu início na página anterior (239 página).
[Mais](https://unisuamgrad.grupoa.education/plataforma/lti-launch/?type=library&id=69292410&tokenId=d016fa82-488b-4da9-98b0-5209e46cec4b)


Tecnologia da Informação para Gestão - Em Busca do Melhor Desempenho Estratégico e Operacional
Inicie a sua leitura na página 46, a partir do tópico 2.4 (Infraestruturas de TI, computação em nuvem e serviços) e finalize na página 50 (Questões a considerar ao mover cargas de trabalho da empresa para a nuvem).
[Mais](https://unisuamgrad.grupoa.education/plataforma/lti-launch/?type=library&id=69292411)


## REFERÊNCIAS BIBLIOGRÁFICAS E CRÉDITOS DE IMAGENS

DIAN, Maurício de Oliveira; PEREIRA, Marco Antônio Alves. A contribuição da virtualização e a consolidação de servidores para redução de TCO. Revista Interface Tecnológica, v. 10, n. 1, p.27-35, 2013. Disponível em:http://www.fatectq.edu.br/interfacetecnologica/arquivos/volume10/artigo03.pdf. Acesso em: 18 maio 2015.

Hed hat. CLOUD COMPUTING: What is IT infrastructure? Disponível em:https://www.redhat.com/en/topics/cloud-computing/what-is-it-infrastructure Acesso em: 15-12-2020.

Hed hat. What is cloud computing? Disponível em: https://www.redhat.com/en/topics/cloud
Acesso em: 15-12-2020.

Leading Edge. How is Cloud Computing Different from Traditional IT Infrastructure? Disponível em: https://www.leadingedgetech.co.uk/it-services/it-consultancy-services/cloud-computing/how-is-cloud-computing-different-from-traditional-it-infrastructure/ Acesso em: 15-12-2020.

TURBAN, Efraim; VOLONINO, Linda. Tecnologia da informação para gestão: em busca do melhor desempenho estratégico e operacional. Tradução de Aline Evers. 8. ed. Porto Alegre: Bookman, 2013.

UNIMED. CASO DE SUCESSO VMWARE. Unimed Juiz de Fora adota computação em nuvem
com VMware. Disponível em: https://www.vmware.com/files/br/pdf/customers/VMware-Unimed-Juiz-de-Fora-12Q4-POR-Case-Study.pdf?src=WWW_customers_VMware-Unimed-Juiz-de-Fora-12Q4-POR-Case-Study.pdf. Acesso em 15/12/2020.

Bancos de imagens Pexels, Pixabay e Shutterstock.
SAGAH, 2020.

