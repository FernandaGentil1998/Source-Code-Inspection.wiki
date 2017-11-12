Welcome to the Source-Code-Inspection wiki!


-O CSU03 necessita de um fluxo para tratar caso o valor não consiga ser representado com notas, no caso centavos, assim limitando a experiência do usuário. Omissão do levantamento com severidade alta já que afeta o produto.
-O CSU01 e CSU03 precisam explicitar que o uso exclusivo de notas é uma regra de negócio. Omissão do levantamento com severidade média já que não afeta o produto.
-O CSU03 não trata o caso de não ter notas suficientes para o troco. Omissão do levantamento com severidade alta já que afeta o produto.
Não foi informado o valor das notas que serão usadas. Omissão de severidade baixa pois não atrapalha o produto.
-O CSU03 não trata caso o usuário tenha zero de saldo. Omissão de severidade alta pois atrapalha demais o produto.
No diagrama de Sequencia Solicitar bilhete precisa de um método que reduziria o saldo do usuário antes de demonstrar na tela o quanto lhe resta. Omissão severidade media.
-O Diagrama Solicitar troco tem o mesmo problema só que o dele é de não zerar o saldo do usuário antes de demonstrar o saldo. Omissão severidade media.
