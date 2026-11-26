# RocketCore

**Framework de computação científica em C++ para dinâmica rotacional de corpos rígidos e simulação aeroespacial educacional.**

[English](README.md) · [Arquitetura](docs/ARCHITECTURE.md) · [Modelo matemático](docs/MATHEMATICS.md) · [Verificação](docs/VERIFICATION.md) · [Roadmap](docs/ROADMAP.md)

## Sobre o projeto

O RocketCore é um projeto pessoal de engenharia computacional voltado ao estudo da dinâmica rotacional tridimensional, com foco em integração numérica, tensores de inércia, quatérnios, conservação de energia e momento angular. A motivação vem dos interesses de pesquisa em aerodinâmica e dinâmica rotacional de veículos aeroespaciais experimentais.

O núcleo será desenvolvido em C++20, inicialmente sem interface gráfica, para permitir experimentos numéricos reproduzíveis e construir uma base de software científico. Não é uma ferramenta oficial do CEFET/RJ, do Abaquar ou de outra instituição.

**Status atual:** fase de planejamento. Ainda não há solver implementado, resultados numéricos ou validação experimental.

## Objetivos

- Aprender C++ moderno aplicado à engenharia.
- Investigar a influência da distribuição de massa na rotação de corpos rígidos.
- Comparar métodos de integração e estudar a convergência temporal.
- Verificar a conservação de grandezas físicas em condições conhecidas.
- Desenvolver documentação científica e testes automatizados.
- Criar uma base para futuras pesquisas em dinâmica de voo passiva, sujeitas à avaliação do orientador.

## Primeira versão (v1.0)

O escopo inicial é a dinâmica rotacional de corpos rígidos com massa e inércia constantes, incluindo movimento livre, casos didáticos com torque prescrito, integração Euler/RK4, representação por quatérnios, diagnósticos físicos e exportação CSV. A versão não implementará propulsão, controle de voo, atuação física nem integração com veículos reais.

## Tecnologias

C++20, CMake, Eigen, GoogleTest, GitHub Actions e Python opcional para análise independente e gráficos.

## Planejamento

| Semana | Entrega esperada |
|---|---|
| 1 | Ambiente, Git, CMake e fundamentos de C++ |
| 2 | Vetores, matrizes, quatérnios e testes |
| 3 | Modelo rotacional e referenciais |
| 4 | Integração temporal e diagnósticos |
| 5 | Experimentos de rotação livre |
| 6 | Verificação numérica e refinamento temporal |
| 7 | CLI, exportação e reprodutibilidade |
| 8 | Revisão técnica, documentação e release |

O prazo é uma estimativa para uma implementação reduzida, não uma garantia. A futura extensão para dinâmica translacional e rotacional 6-DOF passiva dependerá do sucesso da primeira etapa.

## Autor

Pedro Fernandes da Costa — graduando em Engenharia Mecânica, CEFET/RJ (Itaguaí).

Projeto pessoal em desenvolvimento. A licença ainda será definida. Não utilizar para aplicações críticas ou operacionais.
