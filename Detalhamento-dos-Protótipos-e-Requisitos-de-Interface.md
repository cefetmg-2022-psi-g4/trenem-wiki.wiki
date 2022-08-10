# Interface de usuário [Tela Inicial]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168478431-72d4e748-fef3-441a-b81c-c5b1548a2d2c.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Obter uma conta | Opções para acessar uma conta entre logar ou cadastrar | Logar ou Cadastrar  | Caixa de Seleção |  Campo obrigatório.|

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |- | -|-|

# Interface de usuário [Cadastro de Conta]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168478712-e1e9601e-ffdb-4c3f-9b69-3cc9f1c46c68.png)


**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Nome | Nome completo do solicitante | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 40 caracteres. |
| 2 | Email |  Email completo do solicitante | Caracteres alfanuméricos  | Texto  |  Campo de preenchimento obrigatório, máximo 40 caracteres no formato email|
| 3 | Senha | Senha do solicitante| Caracteres alfanuméricos|Texto |Campo de preenchimento obrigatório, mínimo 8 caracteres, incluindo número e caracter especial. |
| 4 | Foto | Foto do solicitante| Image|Image |Campo de preenchimento não obrigatório, máximo 16MB |

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Cadastrar | Cadastrar a solicitação de um projetor e redirecionar para a interface da tela inicial|Obedecer às restrições dos campos.|
| 2 | Cancelar  | Cancela a solicitação de um projetor e limpar os campos preenchidos na interface  | Não se aplica |

# Interface de usuário [Login de Conta]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168478730-750e3446-8ea8-4ea1-b056-7b14b344e0bc.png)


**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Email |  Email completo do solicitante | Caracteres alfanuméricos  | Texto  |  Campo de preenchimento obrigatório, máximo 40 caracteres no formato email|
| 2 | Senha | Senha do solicitante| Caracteres alfanuméricos|Texto |Campo de preenchimento obrigatório, mínimo 8 caracteres, incluindo número e caracter especial. |

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Logar | Logar na conta de um projetor e redirecionar para a interface da tela inicial|Obedecer às restrições dos campos.|
| 2 | Cancelar  | Cancela a solicitação de um projetor e limpar os campos preenchidos na interface  | Não se aplica |

# Interface de usuário [Tela Principal]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168481057-acab34fd-d27b-4090-928c-015c57991be9.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | - |  - | -  | -  |  -|

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Abrir Menu de Conta | Ao clicar no botão aparecerá um menu com botões para as interfaces: Tela do Usuário, Tela de Amizades, Tela de Rank. E botão para logout.|Não se aplica|
| 2 | Botões de Jogos  | Ao clicar no botão direciona para tela do jogo escolhido  | Não se aplica |

# Interface de usuário [Tela de Jogo]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168479235-280b0720-fe0f-4970-ae88-10705de08794.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Configurações do jogo | Opção para configurações do modo de jogo, se precisar. | Caracteres alfanuméricos,Números  | Caixa de Seleção, Números |  Campos obrigatórios, se houver.|

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Iniciar Jogo | Iniciar o jogo direcionando para as telas de questões|Não se aplica|
| 2 | Voltar  | Voltar à tela inicial  | Não se aplica |

# Interface de usuário [Tela de Questões]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168478495-575e761f-e3de-4b31-aeb0-8f059d6db645.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Respostas | Opções das respostas de múltipla questão. | Opções disponíveis  | Caixa de Seleção |  Campo obrigatório.|

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Próxima | Ir à próxima questão|Não se aplica|
| 2 | Voltar  | Voltar à questão anterior  | Não se aplica |
| 3 | Finalizar  | Finalizar o jogo e retornar os pontos  | Não se aplica |

# Interface de usuário [Tela de Revisão]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168478643-d631212e-0950-4107-b111-50b766372a62.png)


**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | - |- |  - |-  | - |

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Próxima | Ir à próxima questão|Não se aplica|
| 2 | Voltar  | Voltar à questão anterior  | Não se aplica |
| 3 | Finalizar  | Finalizar a revisão  | Não se aplica |

# Interface de usuário [Tela do Usuário]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168480321-424f0b00-3a48-45f4-9203-9123cf671fb7.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Nome | Nome completo do solicitante | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 40 caracteres. |
| 2 | Email |  Email completo do solicitante | Caracteres alfanuméricos  | Texto  |  Campo de preenchimento obrigatório, máximo 40 caracteres no formato email|
| 3 | Senha | Senha do solicitante| Caracteres alfanuméricos|Texto |Campo de preenchimento obrigatório, mínimo 8 caracteres, incluindo número e caracter especial. |
| 4 | Foto | Foto do solicitante| Image|Image |Campo de preenchimento não obrigatório, máximo 16MB |


**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Editar | Editar os dados da conta abrindo um modal para a inserção dos novos dados.|Respeitando as restrições dos campos|

# Interface de usuário [Tela de Amizade]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168479720-807624dc-1c9e-4ff4-b6b7-93a30634ca6d.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Procurar contas | Com o email de outra conta, procure o usuário. | Caracteres alfanuméricos  | Texto |  Campo de preenchimento obrigatório, máximo 40 texto no formato email.|

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |Pedir amizade | Ao encontrar uma conta, aparece o botão para pedir amizade|Não se aplica|
| 2 | Aceitar amizade  | Quando um usuário solicitar amizade a você, aparecerá a opção de aceitar  | Não se aplica |
| 3 | Recusar amizade  | Quando um usuário solicitar amizade a você, aparecerá a opção de recusar  | Não se aplica |

# Interface de usuário [Tela de Ranks]

**Leiaute sugerido**
> ![image](https://user-images.githubusercontent.com/69865140/168481774-67399b66-e609-465b-a2f1-332142c4fba9.png)

**Campos**
|#| Nome | Descrição | Valores válidos | Tipo |Restrições|
|:-:|:-|:-|:-|:-|:-|
| 1 | Tipo de Rank | Opções para ver ranks entre amizade ou globais | Amigos ou Global  | Caixa de Seleção |  Campo inicialmente definido como Amigos.|

**Comandos**
|#| Nome | Ação |Restrições|
|:-:|:-|:-|:-|
| 1 |- | -|-|