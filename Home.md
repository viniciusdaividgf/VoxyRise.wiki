# **CONFIGURAÇÃO DE ARQUIVOS DE ARMAS**

# DOCUMENTAÇÃO


Esta documentação descreve o funcionamento completo do sistema de configuração de armas do VoxyRise, um módulo dedicado ao carregamento, interpretação e aplicação de definições de armas personalizadas dentro do ambiente do plugin. Os arquivos de configuração utilizam o formato **YAML** e têm como finalidade fornecer uma estrutura flexível, modular e extensível que permita a criação de armas realistas, funcionais e totalmente personalizadas, sem necessidade de modificar o código-fonte do plugin.

### Finalidade dos Arquivos de Configuração

Cada arquivo representa uma arma individual e contém seções parâmetros que definem tudo relacionado a ela.
Esses parâmetros estão divididos em seções, explicadas a seguir. Arquivos são carregados automaticamente pelo VoxyRise durante a inicialização do servidor e servem como base operacional para todas as interações com armas no jogo.

SEÇÕES

## SHOOT

A seção shoot é responsável por todo o comportamento relacionado ao disparo da arma.
Ela controla desde a lógica do projétil — como dano, velocidade e alcance — até elementos de feedback visual e sonoro, como partículas, trilhas e efeitos de impacto.

Trata-se de uma das seções mais importantes da configuração, pois define diretamente a sensação, o realismo e o papel tático da arma dentro do jogo.
É aqui que a arma ganha identidade funcional: sua cadência, precisão, impacto e estilo de disparo.

A seguir estão descritos todos os parâmetros disponíveis na seção, acompanhados de suas finalidades e orientações de uso.



### SHOOT