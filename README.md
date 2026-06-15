O MauiAppFit é uma aplicação desenvolvida em .NET MAUI com o objetivo de auxiliar usuários no registro e acompanhamento de atividades físicas. Além de armazenar informações sobre os exercícios realizados, o aplicativo também registra o peso corporal associado a cada atividade, permitindo o acompanhamento da evolução física ao longo do tempo.

O projeto foi desenvolvido utilizando a arquitetura MVVM (Model-View-ViewModel), promovendo uma melhor organização do código, separação de responsabilidades e maior facilidade de manutenção da aplicação. Todos os dados são persistidos localmente por meio de um banco de dados SQLite.

# Funcionamento

A navegação do aplicativo é organizada através de uma barra inferior contendo três seções principais.

Nova Atividade

A tela Nova Atividade é responsável pelo cadastro e edição dos registros de atividades físicas.

Nela, o usuário pode informar:

Descrição da atividade realizada;
Data da atividade;
Peso corporal registrado no momento;
Observações adicionais.

Após o preenchimento dos dados, o registro é armazenado no banco de dados SQLite. Quando a operação é concluída, o usuário é automaticamente direcionado para a lista de atividades cadastradas.

A mesma tela também é utilizada para edição de registros existentes, carregando automaticamente os dados previamente armazenados.

Minhas Atividades

A tela Minhas Atividades apresenta todos os registros cadastrados em uma lista organizada do mais recente para o mais antigo.

Entre as funcionalidades disponíveis estão:

Visualização de todas as atividades registradas;
Pesquisa por descrição através de uma barra de busca;
Atualização da lista utilizando o recurso de pull-to-refresh;
Edição de registros existentes;
Exclusão de atividades cadastradas.

Ao selecionar um item da lista, o usuário é direcionado novamente para a tela de cadastro, permitindo a consulta ou alteração das informações registradas.

Sobre

A tela Sobre apresenta informações gerais sobre a aplicação, descrevendo sua finalidade e seus principais recursos.

# Conceitos Aplicados

Durante o desenvolvimento deste projeto foram utilizados os seguintes conceitos:

Desenvolvimento de aplicações móveis utilizando .NET MAUI;
Implementação da arquitetura MVVM (Model-View-ViewModel);
Separação entre interface, lógica de apresentação e modelos de dados;
Persistência de informações utilizando banco de dados SQLite;
Navegação entre páginas e gerenciamento de abas;
Utilização de Data Binding para atualização automática da interface;
Implementação de operações de cadastro, edição, consulta e exclusão de registros (CRUD);
Uso de coleções observáveis para atualização dinâmica da interface;
Implementação de pesquisa e filtragem de dados;
Aplicação de comandos e propriedades em ViewModels.

Diferentemente dos projetos anteriores, que concentravam a maior parte da lógica diretamente nas páginas e em seus arquivos de código associado, este projeto introduziu uma estrutura arquitetural mais organizada, promovendo melhor separação de responsabilidades entre interface, lógica de negócio e dados.

Além disso, foram reforçados conhecimentos relacionados ao uso do SQLite, Data Binding, navegação entre telas e desenvolvimento de aplicações escaláveis e de fácil manutenção.
