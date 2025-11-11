Algoritmo "concessionaria_de_carros"
//  
//  
// Autor: David, Giovanna, Guilherme!
// Atualização: 5 carros de cada marca (Volkswagen, Chevrolet, Toyota, Hyundai, Honda)

Var
   opcaoCarro, formaPagamento, parcelas, opcaoCor: inteiro
   nomeCarro, marcaCarro, corCarro: caractere
   valorCarro, valorFinal, valorParcela: real

Inicio
   escreval("===== CONCESSIONÁRIA PRIME CROSS =====")
   escreval("Escolha o modelo do carro:")
   escreval("===== VOLKSWAGEN =====")
   escreval("1  - Gol             | R$ 65.000,00")
   escreval("2  - Polo            | R$ 96.800,00")
   escreval("3  - Virtus          | R$ 105.000,00")
   escreval("4  - T-Cross         | R$ 118.400,00")
   escreval("5  - Nivus           | R$ 122.000,00")
   escreval("===== CHEVROLET =====")
   escreval("6  - Onix            | R$ 78.500,00")
   escreval("7  - Tracker         | R$ 128.900,00")
   escreval("8  - S10             | R$ 198.000,00")
   escreval("9  - Spin            | R$ 115.000,00")
   escreval("10 - Cruze           | R$ 152.000,00")
   escreval("===== TOYOTA =====")
   escreval("11 - Corolla         | R$ 132.000,00")
   escreval("12 - Yaris           | R$ 108.000,00")
   escreval("13 - Hilux           | R$ 260.000,00")
   escreval("14 - SW4             | R$ 345.000,00")
   escreval("15 - Corolla Cross   | R$ 185.000,00")
   escreval("===== HYUNDAI =====")
   escreval("16 - HB20            | R$ 82.900,00")
   escreval("17 - Creta           | R$ 139.000,00")
   escreval("18 - Tucson          | R$ 198.500,00")
   escreval("19 - i30             | R$ 120.000,00")
   escreval("20 - Azera           | R$ 250.000,00")
   escreval("===== HONDA =====")
   escreval("21 - Civic           | R$ 145.500,00")
   escreval("22 - City            | R$ 118.000,00")
   escreval("23 - HR-V            | R$ 165.000,00")
   escreval("24 - WR-V            | R$ 112.000,00")
   escreval("25 - Accord          | R$ 235.000,00")
   escreva("Opção escolhida: ")
   leia(opcaoCarro)

   escolha opcaoCarro
      // VOLKSWAGEN
      caso 1
         marcaCarro <- "Volkswagen"
         nomeCarro <- "Gol"
         valorCarro <- 65000
      caso 2
         marcaCarro <- "Volkswagen"
         nomeCarro <- "Polo"
         valorCarro <- 96800
      caso 3
         marcaCarro <- "Volkswagen"
         nomeCarro <- "Virtus"
         valorCarro <- 105000
      caso 4
         marcaCarro <- "Volkswagen"
         nomeCarro <- "T-Cross"
         valorCarro <- 118400
      caso 5
         marcaCarro <- "Volkswagen"
         nomeCarro <- "Nivus"
         valorCarro <- 122000

      // CHEVROLET
      caso 6
         marcaCarro <- "Chevrolet"
         nomeCarro <- "Onix"
         valorCarro <- 78500
      caso 7
         marcaCarro <- "Chevrolet"
         nomeCarro <- "Tracker"
         valorCarro <- 128900
      caso 8
         marcaCarro <- "Chevrolet"
         nomeCarro <- "S10"
         valorCarro <- 198000
      caso 9
         marcaCarro <- "Chevrolet"
         nomeCarro <- "Spin"
         valorCarro <- 115000
      caso 10
         marcaCarro <- "Chevrolet"
         nomeCarro <- "Cruze"
         valorCarro <- 152000

      // TOYOTA
      caso 11
         marcaCarro <- "Toyota"
         nomeCarro <- "Corolla"
         valorCarro <- 132000
      caso 12
         marcaCarro <- "Toyota"
         nomeCarro <- "Yaris"
         valorCarro <- 108000
      caso 13
         marcaCarro <- "Toyota"
         nomeCarro <- "Hilux"
         valorCarro <- 260000
      caso 14
         marcaCarro <- "Toyota"
         nomeCarro <- "SW4"
         valorCarro <- 345000
      caso 15
         marcaCarro <- "Toyota"
         nomeCarro <- "Corolla Cross"
         valorCarro <- 185000

      // HYUNDAI
      caso 16
         marcaCarro <- "Hyundai"
         nomeCarro <- "HB20"
         valorCarro <- 82900
      caso 17
         marcaCarro <- "Hyundai"
         nomeCarro <- "Creta"
         valorCarro <- 139000
      caso 18
         marcaCarro <- "Hyundai"
         nomeCarro <- "Tucson"
         valorCarro <- 198500
      caso 19
         marcaCarro <- "Hyundai"
         nomeCarro <- "i30"
         valorCarro <- 120000
      caso 20
         marcaCarro <- "Hyundai"
         nomeCarro <- "Azera"
         valorCarro <- 250000

      // HONDA
      caso 21
         marcaCarro <- "Honda"
         nomeCarro <- "Civic"
         valorCarro <- 145500
      caso 22
         marcaCarro <- "Honda"
         nomeCarro <- "City"
         valorCarro <- 118000
      caso 23
         marcaCarro <- "Honda"
         nomeCarro <- "HR-V"
         valorCarro <- 165000
      caso 24
         marcaCarro <- "Honda"
         nomeCarro <- "WR-V"
         valorCarro <- 112000
      caso 25
         marcaCarro <- "Honda"
         nomeCarro <- "Accord"
         valorCarro <- 235000

      outrocaso
         escreval("Opção inválida! Encerrando o programa.")
         pare
   fimescolha

   escreval("===== ESCOLHA A COR DO CARRO =====")
   escreval("1 - Prata")
   escreval("2 - Preto")
   escreval("3 - Branco")
   escreval("4 - Azul")
   escreval("5 - Vermelho")
   escreval("6 - Cinza")
   escreval("7 - Verde")
   escreva("Digite a opção da cor: ")
   leia(opcaoCor)

   escolha opcaoCor
      caso 1
         corCarro <- "Prata"
      caso 2
         corCarro <- "Preto"
      caso 3
         corCarro <- "Branco"
      caso 4
         corCarro <- "Azul"
      caso 5
         corCarro <- "Vermelho"
      caso 6
         corCarro <- "Cinza"
      caso 7
         corCarro <- "Verde"
      outrocaso
         escreval("Cor inválida! Cor padrão definida: Preto.")
         corCarro <- "Preto"
   fimescolha

   escreval("===== FORMAS DE PAGAMENTO =====")
   escreval("1 - Débito (15% de desconto)")
   escreval("2 - Crédito à vista (sem desconto)")
   escreval("3 - Parcelado até 12x (juros de 10%)")
   escreva("Escolha a forma de pagamento: ")
   leia(formaPagamento)

   escolha formaPagamento
      caso 1
         valorFinal <- valorCarro * 0.85
         escreval("Pagamento no DÉBITO selecionado.")
         escreval("Desconto de 15% aplicado.")
         escreval("Valor final com desconto: R$ ", valorFinal:0:2)
      caso 2
         valorFinal <- valorCarro
         escreval("Pagamento no CRÉDITO à vista selecionado.")
         escreval("Sem desconto aplicado.")
         escreval("Valor final: R$ ", valorFinal:0:2)
      caso 3
         escreval("Digite o número de parcelas (1 até 12): ")
         leia(parcelas)
         se (parcelas < 1) ou (parcelas > 12) entao
            escreval("Número de parcelas inválido! Encerrando compra.")
            pare
         fimse
         valorFinal <- valorCarro * 1.10
         valorParcela <- valorFinal / parcelas
         escreval("Pagamento PARCELADO selecionado.")
         escreval("Juros de 10% aplicado.")
         escreval("Valor total com juros: R$ ", valorFinal:0:2)
         escreval("Parcelas de ", parcelas, "x de R$ ", valorParcela:0:2)
      outrocaso
         escreval("Opção de pagamento inválida! Encerrando.")
         pare
   fimescolha

   escreval("===== RESUMO DA COMPRA =====")
   escreval("Marca: ", marcaCarro)
   escreval("Modelo: ", nomeCarro)
   escreval("Cor: ", corCarro)
   escreval("Valor base: R$ ", valorCarro:0:2)
   escreval("Valor final: R$ ", valorFinal:0:2)
   se formaPagamento = 3 entao
      escreval("Parcelado em ", parcelas, "x de R$ ", valorParcela:0:2)
   fimse

   escreval("?? Obrigado por comprar na Prime Cross! Volte sempre!")
Fimalgoritmo
