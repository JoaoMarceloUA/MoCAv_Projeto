# Projeto MoCAv
## Grupo CR7-JJ
Alexandre Ferreira - Nºmec: 120527
João Anunciação - Nºmec: 124537
Tiago Leitão - Nºmec: 108387

## Problema
Mudança de fase sólido-líquido
(fusão/descongelamento do gelo)

## Objetivo
Transferência de calor tridimensional não-estacionária

## Modelo
Modelo de metodo de elementos finitos tridimensional para calculo
de difusão de calor com a superficie de cima com convecção térmica(condicao fronteira de Robin) e as restantes
isoladas termicamente(condicao fronteira de Dirichlet).

## Como executar
Deve ser executado o ficheiro dados.mlx para criação do espaço de variáveis
    propriedades_gelo_agua.mat
Executar os ficheiros individualmente...
    Criação da malha tridimensional e uso de elementos finitos:
        1.FEM_Cubo_3D_.mlx
        2.FEM_3D_Cubo_gelo_completo.mlx
    Aplicação de FFT:
        3.FFT_Perturbacao_oscilatoria.mlx
    Monte Carlo e indíce de Sobol:
        4.Modelo_Gelo_MonteCarlo_Sobol.mlx