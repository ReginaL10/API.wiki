<h1>criar API sem servidor</h1>

context.res = {
status: 200,
body;'Hello World"
}

const  createMongoClient  =  require ( '../shared/mongoClient' ) ;

módulo . exportações  =  função assíncrona  ( contexto , req ) {   
  const  {  cliente : MongoClient , closeConnectionFn }  =  aguardam  createMongoClient ( ) ;
  const  produtos  =  MongoClient . coleção ( 'produtos' ) ;
  const  res  =  esperar  Produtos . find ( { } ) ;
  const  body  =  await  res . toArray ( ) ;
  closeConnectionFn ( ) ;

  contexto . res  =  {
    status : 200 ,
    corpo
  } ;
}

{

const  createMongoClient  =  require ( '../shared/mongoClient' ) ;

módulo . exportações  =  função assíncrona  ( contexto , req ) {   
  produto  const =  req . corpo ;

 const  {  cliente : MongoClient , closeConnectionFn }  =  aguardam  createMongoClient ( ) ;

 const  produtos  =  MongoClient . coleção ( 'produtos' ) ;
 const  res  =  esperar  Produtos . inserir ( produto ) ;
 closeConnectionFn ( ) ;

 contexto . res  =  {
  status : 201 ,
  corpo : res
} ;
}

const  { MongoClient }  =  require ( 'mongodb' ) ;
const  config  =  {
  url : 'mongodb + srv: // god: dog@cluster0-dfsvs.mongodb.net/dgo? retryWrites = true & w = maioria' ,
} ;

módulo . exportações  =  ( )  =>  nova  promessa ( ( resolver ,  rejeitar )  =>  {
  MongoClient
    . conectar ( config . url ,  {  useNewUrlParser : true ,  useUnifiedTopology : true  } ,  ( err ,  mongoConnection )  =>
      errar
      ? rejeitar ( errar )
      : resolve ( {
          cliente : mongoConnection . db ( config . dbName ) ,
          closeConnectionFn : ( )  =>  setTimeout ( ( )  =>  {
            mongoConnection . close ( ) ;
          } ,  1000 ) ,
          mongoConnection ,
        } )
    ) ;
} ) ; 
 
{
  " ligações " : [
    {
      " authLevel " : " anônimo " ,
      " tipo " : " httpTrigger " ,
      " direção " : " em " ,
      " nome " : " req " ,
      " métodos " : [ " post " ],
      " rota " : " produtos "
    },
    {
      " tipo " : " http " ,
      " direção " : " fora " ,
      " nome " : " res "
    }
  ]
}



const  { MongoClient }  =  require ( 'mongodb' ) ;
const  config  =  {
  url : 'mongodb + srv: // god: dog@cluster0-dfsvs.mongodb.net/dgo? retryWrites = true & w = maioria' ,
} ;

módulo . exportações  =  ( )  =>  nova  promessa ( ( resolver ,  rejeitar )  =>  {
  MongoClient
    . conectar ( config . url ,  {  useNewUrlParser : true ,  useUnifiedTopology : true  } ,  ( err ,  mongoConnection )  =>
      errar
      ? rejeitar ( errar )
      : resolve ( {
          cliente : mongoConnection . db ( config . dbName ) ,
          closeConnectionFn : ( )  =>  setTimeout ( ( )  =>  {
            mongoConnection . close ( ) ;
          } ,  1000 ) ,
          mongoConnection ,
        } )
    ) ;
} ) ;



const  { ObjectID }  =  requer ( 'mongodb' ) ;
const  createMongoClient  =  require ( '../shared/mongoClient' ) ;

módulo . exportações  =  função assíncrona  ( contexto , req ) {   
  const  { id }  =  req . params ;

  const  {  cliente : MongoClient , closeConnectionFn }  =  aguardam  createMongoClient ( ) ;
  const  produtos  =  MongoClient . coleção ( 'produtos' ) ;
  const  res  =  esperar  Produtos . findOneAndDelete (
    {  _id : ObjectID ( id ) }
  ) ;
  closeConnectionFn ( ) ;

  contexto . res  =  {
    status : 200 ,
    corpo : res
  } ;
}

{
  " ligações " : [
    {
      " authLevel " : " anônimo " ,
      " tipo " : " httpTrigger " ,
      " direção " : " em " ,
      " nome " : " req " ,
      " métodos " : [ " excluir " ],
      " rota " : " produtos / {id} "
    },
    {
      " tipo " : " http " ,
      " direção " : " fora " ,
      " nome " : " res "
    }
  ]
}

