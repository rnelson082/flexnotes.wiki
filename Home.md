Welcome to the flexnotes wiki!

# Express Syntax

``` const app = express(); ``` 


``` 
app.use(bodyParser.urlencoded({ extended: true });
app.user(bodyParser.json();


app.get('/monsters', (req, res) => { 
  res.send(monster);
}); 

app.post('/monsters', (req, res) => {
   const newMonster = req.body; 
   newMonster.id = monster.length; 
   monster.push(newMonster); 

   res.send(newMonster); 
});


Rails backend vs Node backend

Rails 
1) create Tables
2) DB validations in model
3) Schema 
4) methods in models 

Node 
1) Create schema 
2) create methods (similar to JS prototype)
3) create Model
