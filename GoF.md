## Singleton
Este é um bom padrão de projeto quando se é necessário a criação de uma unica instância de um determinado objeto a fim de diminuir o consumo de recursos. Os Principais objetivos do padrão Singleton são:

    1. Garantir a existência de uma única instância da classe relacionada no sistema;
    2. Disponibilizar um ponto de acesso central a essa instância.

Dentro do projeto ArcoplanVirtual foi utilizado o padrão Singleton no momento de  criar uma  conexão com o banco de dados criando assim uma classe chamada Connectionfactory responsável por criar uma conexão unica com a camada de persistência.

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