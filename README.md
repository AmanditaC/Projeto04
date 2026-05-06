INTRODUÇÃO E CONTEXTO

A ionosfera é a camada da atmosfera terrestre que se estende de aproximadamente 60 a 1.000 km de altitude e é fortemente ionizada pela radiação solar. Seu monitoramento contínuo é essencial para aplicações de telecomunicações, navegação por GPS e previsão de tempestades geomagnéticas. Sistemas de radar de alta frequência (HF) são utilizados para sondar essa camada: pulsos de rádio são emitidos em direção à ionosfera e os sinais refletidos são analisados para determinar se a estrutura ionosférica está bem definida ou não.

O Brasil ocupa uma posição geograficamente privilegiada e ao mesmo tempo desafiadora. O país está situado sobre a Anomalia de Ionização Equatorial, uma região onde a estrutura da ionosfera é altamente irregular e sujeita a perturbações intensas. Neste projeto, você implementará uma Rede Adaline para classificar automaticamente retornos de radar ionosférico, distinguindo sinais que indicam a presença de estrutura eletrônica coerente na ionosfera daqueles que não a indicam.

O projeto utiliza o dataset Ionosphere, disponível no repositório UCI Machine Learning Repository (https://archive.ics.uci.edu/ml/datasets/Ionosphere). O conjunto foi coletado pelo sistema de radar Goose Bay, no Labrador (Canadá), e contribuído por Vince Sigillito do Laboratório de Física Aplicada da Universidade Johns Hopkins. Ele contém 351 amostras de retornos de radar, cada uma descrita por 34 atributos contínuos correspondentes a valores complexos obtidos pela autocorrelação de pulsos de radar emitidos por antenas separadas em fase. O rótulo binário indica se o retorno é good (estrutura ionosférica detectada, classe +1) ou bad (sem estrutura coerente, ou seja, os raios atravessam a ionosfera, classe -1). Do total de amostras, 225 são da classe good e 126 da classe bad.

ATIVIDADES

Realize as seguintes tarefas utilizando o dataset fornecido:

  1. Preparação dos dados: carregue o dataset e recodifique o rótulo de classe para valores numéricos bipolares: +1 para good e -1 para bad. Verifique se há valores ausentes ou atributos constantes que devam ser removidos antes do treinamento. Em seguida, normalize todos os atributos utilizando a padronização Z-score. Justifique algebricamente a necessidade da normalização para que o processo da regra Delta seja estável.

  2. Implemente uma rede Adaline para a classificação. Neste caso, pode-se utilizar implementações já disponíveis nas bibliotecas da sklearn. Separe os dados em 80% treino e 20% teste com divisão estratificada. Realize um estudo sobre valores distintos da taxa de aprendizagem (ex: 10⁻⁴, 10⁻³, 10⁻², 5×10⁻², 10⁻¹), mantendo fixos o número máximo de épocas (N=200) e o conjunto de treino. Para cada valor, plote a curva de convergência da função de perda em função das épocas de treinamento. Com base nos gráficos, escolha um valor de η que proporciona convergência mais suave e que resulte em um valor menor da função de perda.

  3. Após treinar com o melhor η identificado na atividade anterior, classifique as amostras de teste. Calcule e apresente a matriz de confusão, a acurácia global e as métricas de precisão, recall e F1-score.

  4. Com base na análise anterior, considerando que a classe bad representa ausência de estrutura ionosférica — o que em sistemas operacionais pode indicar falha de transmissão ou interferência —, qual tipo de erro de classificação seria mais crítico em uma aplicação real de monitoramento automático? Justifique.
