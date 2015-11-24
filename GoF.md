## Singleton
Este é um bom padrão de projeto quando se é necessário a criação de uma única instância de um determinado objeto a fim de diminuir o consumo de recursos. Os Principais objetivos do padrão Singleton são:
    
1. Garantir a existência de uma única instância da classe relacionada no sistema;
2. Disponibilizar um ponto de acesso central a essa instância.

Dentro do projeto ArcoplanVirtual foi utilizado o padrão Singleton no momento de  criar uma  conexão com o banco de dados criando assim uma classe chamada Connectionfactory responsável por criar uma conexão única com a camada de persistência.

Código da [ConnectionFactory](https://github.com/Arcoplan/ArcoplanVirtual/blob/master/src/dao/ConnectionFactory.java): 


    public class ConnectionFactory {
	
	
	    public Connection getConnection(){
		    Connection con = null;
		
		    try{
			    Class.forName("com.mysql.jdbc.Driver");
			    System.out.println("Conecting database");
		        	con = DriverManager.getConnection("jdbc:mysql://localhost:3306/arcoplan","root","ideas");
	
		    }
		
		    catch(SQLException e)
		    {
		        	System.out.println("Problem database conecting"+e);
		    }
		    catch(ClassNotFoundException cf)
		    {
		        	cf.printStackTrace();
		    }
		
		    return con;
    	}
    }

---

## Composite
Este padrão nos permite tratar objetos individuais e objetos compostos da mesma maneira.
    
Dentro do projeto, foi utilizado o padrão Composite para a criação de Ambientes (cozinha, sala, banheiro) levando em consideração que os mesmos são produtos (podem ser encomendados por clientes) mas também são compostos de produtos (armários, cadeiras, entre outros).

Abaixo, o a parte do Diagrama de Classes onde se encontra modelado o Composite.

![](http://imgur.com/VwunK0v.png)

---

## Strategy
Este padrão serve para “definir uma família de algoritmos, encapsular cada uma delas e torná-las intercambiáveis. Strategy permite que o algoritmo varie independentemente dos clientes que o utilizam” (como definido no livro do GoF).
    
Dentro do projeto, foi utilizado o padrão Strategy para o contexto de tipo de pessoa: Física ou Jurídica.

Abaixo, o a parte do Diagrama de Classes onde se encontra modelado o Strategy.

![](http://imgur.com/iWWqWNg.png)