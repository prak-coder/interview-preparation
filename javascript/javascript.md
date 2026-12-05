JavaScript Revision

    fundamentals 1
    -javascript is a dynamically typed language meaning only values have types not variables
     variable can change holding diff types at different times of program
    -data types and variables let const var.. use const always less variable mutation less bugs 
       firstname='global' works property on global obj
    Data Types
    1.Number Infinity, -Infinity and NaN.
    2.BigInt number greater than 2^53-1 9007199254740991 const bigInt = 1234567890123456789012345678901234567890n;
    3.String '',"",``
    4.Boolean true false
    5.null not object ref but “nothing”, “empty” or “value unknown”.
    6.undefined  unassigned
    7.Symbol typeof Symbol("id") // "symbol"
    8.Objects all else 
        typeof Math // "object"  (1)
        typeof null // "object"  (2) ----error/mistake from early js days 
       typeof alert // "function"  (3)
    -math operators,assignment,logical,comparison +,-,*,/, && || ! += -= ++ -- <> <= >= !==
    --Strings and Template Literals '' "" ``
    -if/else type convers Number(),String and coercion + when string will convert to string
    - Truthy and Falsy Values uneon undefined,null,'',0,NaN
    -'==' type coercion vs '===' data type check
    -JavaScript was originally built to run exclusively inside web browsers. If the core  JavaScript  language had native file system I/O capabilities (like Python's open()), visiting a malicious website could allow the site's script to read your private files, delete your operating system, or access your webcam without permission.
   -v8 spidermonkey engines follow ecmascript blind no I/O. browser and node are envi provide apis,ecmascript just spec js imple changes acc to env  eg.sort() v8-timsort spidermonkey mergesort
    for fs,http and dom.. also they manage Event Loop, Task Queue, and Microtask Queue to handle asynchronous code like setTimeout or fs.readFile.
    -closures and eventloop are internal mechanism we cant control
      eventloop--
      1.call stack(all sync code)
      2.microtask(promise)[if creates another micro it runs]
      3.one macro (settimeout)
      4.Repeat: Check the Microtask Queue again (and empty it), render UI updates (in browsers), then grab the next Macrotask

   -js revision let const var are hoisted,var a is intialized with undefined ReferenceError is a subclass of Error.
   -switch no break execute next case. default when all cases fail
   -expression produce value statement is if,switch.. `{expression}`
   -terenary operator condition ? expressionIfTrue : expressionIfFalse

fundamentals 2
   -'use strict' warns uncaught ReferenceError and reserved key word
   -continue and break are key words in loops break breaks the loop continue the loop
   -use Date.now() for clock or stop watch with setinterval bcs of how js executes bts single thread nature and browser envir browser sleep mode/load big image
   -expression computes to a value. statement dont change value but alters the state of the program.
   control structures like if for are statement variable dec and assignment are also statements
  -arrow func => seperates parameters and body of func mostly used when func(unnamed) are passed as argu to other func eg [1,2,3].map((val) => val *2)
  -console.log(["1", "2", "3"].map((val) => parseInt(val))); works but map( parseInt(val)) fails bcs parseInt expects more arguments
  -if a value is not a number,string boolean symbol null or undefined its an object
  -function are reusable blocks of code def parameters.. call/invoke/execute funct with values arguments. DRY donot repeat yourself.. default return undefined
  -function declration -hoisted can be used before declaration func expression not hoisted will get ReferenceError cant use before intializion
 -arrow func argu => returnvalue if (arg1,arg2) =>{lines code explixit return value} doesnot have own this keyword
-func can call other functions
-Arrays are numbered ds =[] literal const colors= new Array('red','blue') colors[0],colors.length
--pop vs push -last element.. element shift vs unshift 1st element 0000->0-pop 0000<-0 push shift 0<-000 0->00 unshift indexOf() includes('red') true/false
-objects key-value ds const troy ={} order doesnot matter troy.firstname or  troy['firstname'(exp)]
-objetcs can have methods bcs func express are values calcAge :fun(){} this points to object calling it. arrays are also objects bcs they have methods
-for(let i=0;i<=10;i++){} while(i<=10){} continue - continue loop without going to next.. break breaks the loop completely
-loop can work backwards and loop inside loop is possible exercise loop contain repeat loop inside
-while loop doesnt need counter just condition.. eg roll dice till you roll 1 login user till correct email/password

DOM and Events
   -Document object model structured representation of html documents.allow js to acess html el and css styles and to manipulate them
   -dom tree structure by browser html load.. document obj special obj entry to DOM
   -dom methods and property are part of web APIs..timers,fetch are eg of web API
   -So the browser is a safety layer: websites are untrusted code from strangers, and Web APIs expose only what’s safe, with the user in control.cant close broswer or read history
   -window is the global obj it contains document,timers(setinterval) fetch localstorage 
   -queryselector,All,getelementbyid/tag/class.. .value for input elements .textContent only text string.. innerHtml to get entire html inside it
   -window-browser tab/window..document-current html page
   -Events happen on DOM elements (and bubble up to the document). We use addEventListener('click', callbackFn), which is a higher-order function. We only pass the function reference, and the browser triggers it for the JS engine to execute when the event occurs
   -chrome(v8,blink)..blink-html,css and webapis.. v8-js and webassembly..writes complex, math-heavy code in C++, Rust, or Go compile to .wasm(0 and 1)-v8 runs it..wasm cant touch dom or css..for heavy tasks (3d rendering/physics/video editing ).. eg.figma(c++ to wasm),google earth and photoshop web...
   -Math.trunc(Math.random() * 20) + 1(1-20) document.queryselector('body').style.backgroundColor='green' manipulate css styles
   -queryselectorAll('.btn') returns a NodeList like an array..no map filter to array [...nodelist]/ Array.from()
   -'click' one of event of PointerEvent.. when event happen the e is passed to callbackFn


js bts 
   -high level -- c low level fast.. memory management
   -garbage collected memory management 
   -interpreted/jit compiled.. js engine..
   -multipradim.. procedural,oop,functional..
   -proto type based in heritance.. [1,2,3].push => Array.proty
    eg:java class based inheritance
   -first class func.. stored in variables.. passed into and returned from another func
   -dynamic.. variable can hold different values in course of program.. weakly typed-does type coercion 
   -single threaded non blocking concurrency model
      -concurrency model how js handle multiple tasks happening at same time 
      -js single thread-- do one thing at a time.. long running task..fetch data .. block thread..
      -event loop no blocking--executes in background and puts in main thread when task is completed
      -js engine call stack (code execution execution context) heap(obj in memory)
      -compilation source code --binary file--execution
      -interpreted sc--execution line by line
      -jit sc---machinecode--execution (immediately and no file)
      -js engine -->parsing- ds called AST abstract syntax tree (syntax errors)-->compilation-->execution optimized
      -js runtime in browser{
         js engine{heap, call-stack}
         web-api{timers,fetch,DOM}
         callback-Queue{onclick,timer,data}
         event-loop puts func from callback que in call stack when empty
      }
      -js runtime in Nodejs{
         js engine{heap, call-stack}
         {c++ bindings- low level file read open network socket
          and thread pool-libuv-handles heavy blocking tasks-file I/0
          }
         callback-Queue{multiple Queues,Microtask que ,event loop phase ques}
         event-loop puts func from callback que in call stack when empty
      }
      -creation of global execution context top level code-->execute toplevel code inside global EC-->execute functions and waiting callbacks
      -inside execution context 
                     EC{
                        1.variable_environ
                           -let const var declarations,functions and argument object 
                        2.scope chain 
                        3.this keyword 
                     } (ec for arrow func no this and arguments obj)
      -inside call stack 1.global-- first() -- second() after return removed from callstack global removed when tab closes

      -scoping:program variables are organized and accesed
      -lexical scoping scoping controlled by placement of func and blocks in code
      -scope:space/env in which variable is declared (var env in case of funct) 1.global 2.function 3.block scoped
     -global scope.. outside func or block..  everywhere access  
     -func scope.. access only inside func
     -ES6 block scope.. acesss inside block (let const).. var func scope.. functions are block scoped (only strict mode)
     -scope chain and variable look up in scope chain.. second--first--global.. first func dont have acess to second chain variable..
     --scope chain has nothing to do with order of func calls 
    
    hoisting and TDZ
     -hoisting:some type of variable acess/usable before declaration variable lifted to top of scope 
             bts:ec{variable_environ,scope_chain,this} before execution code scanned for variable declaration and for each variable a  new property created in variable_environ_object
                           hoisted       inital_value        scope
         func declaration    yes         actual func         block(strict)
         var variables       yes         undefined           func
         let and const       no(yes)     unintialized(tdz)   block
         variables
         func expess         depends on let/const or var                            
         and arrow 

         es6 tdz to avoid and catch errors using variables before declaration is bad practice and should be avoided .. make const variable actually work

         why hoisting: use func before dec (mutual recursion )..var hoisting byproduct

         best practice:
             dont use var,use let and const(var also create prop on global obj)
             dont use functions or variable before declaring them
             declare variables at the top of their scope(top of file,top of func,start of block)
             never use arrow fuct as methods
         
         this
            -special variable created for every ec(execution context)(function)
            -points to the owner of the func in which this keyword is used
            -not static .how func is called only assigned when func actually called
        method  this    <Obj that is calling the method>
        simple  this    undefined(strict) otherwise globalobject
        func 
        call 
        arrw    this    this of surrounding func (lexical this)
        event
        listener this   dom  el that handler is attached to(not arrw func)
        new call apply and bind 
      ** this doesnot point to func iself and not to variable environment
       - no arguments variable available inside aroww function
       -var firstname='jeff'--- prop on window obj -- troy.greet() is an arrw so window and 
       'hi jeff' .. so dont use var and no arrw func as methods
       -normal func call inside a method.. iszensi() inside calcage()- this is undefined
         sol: self/that pre es6
         sol 2: use arrw func 
      primitive vs reference
      call stack                    heap
      age   adress  val
             001     20            adres   value
     oldage  002     21            AC251    { name:'' age:

     me      003        AC251                            }
     friend

     this is why can use const for non primitive bcs its mutable
     -Object.assign({},troy).. creates a shallow copy(not inside ref are changed)
      - can use external lib-- lodash to create deep clone
    SyntaxError     const x;
    ReferenceError console.log(a) let a;
    TypeError   let a=5; a() 'hi'.push('nn')
    RangeError (Out of Bounds),URIError (Broken Web Links),EvalError (Legacy Error): InternalError (Engine Overload) AggregateError (Multiple Failures): 

Data Structures, Modern Operators and Strings

   destructuring: complex ds to simple
   arrays:
   const [x,y,z]=[1,2,3]//[first,,third]
   a,b,temp.. [a,b]=[b,a] no temp
   [i,,[j,k]]=[1,2,[5,9]] 
   const [p=1,q=1]=[3] default values

   Objects
   const {firstname,birthyear} = troy (order not imp but same prop names)
   const {firstname:officialName,b:p}
   let a=5,b=6 obj={a:'red',b:'blue'}
   ({a,b}=obj)-- otherwise things its code block
   {fri:{a,b}}={fri:{a:1,b:2}}... nested obj 
   function printuser({a,b}){console.log(a,b)} -- destructuring directly in parameters

   spread operator  =... rest operator ... = 
     -const newArr =[...arr,5,6]
     -iterables arrays strings sets maps but not object
     -spread works on all iterables 
     -dominos.orderPizza(...ingredients)
     -es2018 work on objects const newUser ={...user,job:'student'}
     -const userCopy ={...user} // shallow copy
     - spread bcs on right side of '='
     -const [a,b,...others] =[1,2,3,4,5] rest should be the last element
     -const {sat,sun,...weekdays}=alldaysofWeek
     -rest in func  add(...numbers) add(2,3),add(4,5,6)

   short circuiting && and ||
    - or if first value true it short circuit (3||'hi') (null||'hi')-- first truthy value
    -and  (false && null) ('hi' && 5 && 0 && 'ff')  --first falsy value
    -use for default vaues user || 10 and where expression needed as in jsx {expression}

   nullish colasing operator ?? works nullish values (null and undefined)
   noGuest = guests.numguest || 10 // 0 --> 0 so  instead guests.numguest ?? 10 // 0 -- 10 

   for-of loop
      -es6 for(const el of menu) 
      -break and continue work in forof
      -for(const {i,el} of menu.entries()) -to get index value
   
   enhanced object literal 
      -const user = {jobDetails} jobDetails is a obj outside..jobDetails:jobDetails not 
      -const user = {login():{}} -no prop and func expres 
      -calculate prop name const user = {[`day-${weekdays[0]}`]}
   
   Optional chain ?.
      -user?.friends?.[0]?.firstname
      -user?.work?.() - for methods too

   Looping over Objects 
      -keys values and entries
      -Object.keys(user) Object.values(user) Object.entries(user) // on arr colors.entries()
      -for(const x of keys|| values)
   
   Set 
      -es6 set and map
      -iterable of unique values, string also iterable
      -const colorsSet =new Set(['red','blue','yellow','brown','red']) -2nd red ignored
      -.size not length
      -methods colorsSet.has() .add()  .delete() .clear()
      -can loop for(const el of colorsSet)
      -use to create unique value arr [...colorsSet]
      -since they have unique values no need for order(unordered) -preserve order no index 
       based access ~~colorsSet[0]~~
   
   Map
      -obj with any type for prop
      -const rest =new Map() -- empty map then add using set method 
      -.set() can be chained
      -.get('prop name') .has() .delete()
      -can use obj as prop eg rest.set(doc.queryselector(),'dom')
      -const rest =new Map([['name','best'],[1,'street']])
      - obj to map const m = new Map(Object.entries(user))
      -map to array [...rest]
   
   which ds to use
    -data from 1.inside program 2.from ui(form) 3.from web api
    -if(simple list) array || set
    -if(key/value) obj/set
    -use array if- ordered list and manipulate data(lot methods) 
    -sets unique,high performance,remove dupl from arr
    -obj traditional easy to write and acess
    -map performance ,prop not string ,iterable

    Working With Strings
      -'strings'[0],'strings'.length
      -indexOf(),lastindexof() use inside slice(0,4) 4-excluded 
      -toLowercase,touppercase,replace('$',''),trim(),replaceAll,replace(/the/g,'') -regEx
      -includes(),startswith,endswith
      -split(" "),join('_'),padstart(),padend()

A Closer Look at Functions

   default parameters
      -function(a,b=1) 
   primitive vs ref as parameters
      - primitive a copy mutation will not affect
      -ref adress mutation will not affect original
      -js only pass by value no reference.. c++ we can pass address of primitive too

   func class citizen(feature) vs higher oder func(egs)
      -stored i variable pass to func ret from func
      -func are type of object.. have func methods like bind,call etc
      -High Order func -accepts func || returns func || both(called so bcs higher level of abstraction)
      -func return func greet('hello')('troy')

   call,apply,bind
      -methods for func(bcs func obj)
      -obj has book method we copy to new method newBook if called this--undefined
      -book.call(eurroeing(obj this should refer to),a,b(argu of book))
      -apply takes arr..  now bcs destructuring.. book.call(eurroeing,...[a,b])..apply rare used
      -bind doesnt call but returns func const bookEW=book.bind(eurroeing)
      -bind can set param in stone like  const bookEW3=book.bind(eurroeing,3)-- only pass b
      -with event listener (this points to dom el) 
         -document.queryselector('.btn').addEventListener('click',ew.buyplane.bind(ew))
      -bind(null,1,b)

   Immediately Invoked Function Expressions (IIFE)
      -use with async/await
      -(function () {
         console.log("this will run once");
                     })();
      -not a js feature some devs created pattern
      -after es6 create a { use const let}- for private variables no iffe 
      -still can be used
   
   Closures
      -not a feature we explicitly use like array or obj.. happens auto..
      -func has access to variable_environ(VE) of execution context (EC) in which it was created
      -closure:VE attached to func exactly as it was at the time and place it was created
      -console.dir(counter)
      function outer() {
            let count = 0;
            return function inner() {
               count++;
               console.log(count);
            };
            }
            const counter = outer();
            counter();
            counter();
            console.dir(counter)
      //EX1 //-setTimeout()-- also create closures
            let f;
            const a = function () {
            let x = 2;
            f = function () {
               console.log(x * 2);
            };
            };
            const b = function () {
            let y = 2;
            f = function () {
               console.log(y * 3);
            };
            };
            a();
            f();
            console.dir(f);
            b();
            f();
            console.dir(f);

Working with Array
   -arr are objs so have methods
   -slice(0,3)  new array ,slice(-1)-last el,slice() create shallow copy
   -splice same as slice but mutates arr used to delete last el
   -reverse() -mutates
   -concat and join, a1.concat(a2) a.join('-')
  
   forEach loop
      -transfers.forEach((transfer, index, arr) =>{})
      -no break and continue inside forEach
      -same for set and map
      -const currencies = new Map([ ["usd", "us dollar"],  ["euro", "european union"]]);
      -currencies.forEach((value, key, map) => {})
      -const currenciesUnique = new Set(["usd", "euro", "yen", "euro", "yen"]);
      -currenciesUnique.forEach((value, key/_, set) => {});value and  key same bcs unique no index
   
   map,filter,reduce data transformation
      -map new arr after operation on all arr el
      -filter return new arr of el that passed condition
      -reduce reduces el to single value 
      -map((el,i,arr) => {})
      -map doesnot create side effect (pure)
            In programming, a side effect happens when a function modifies something outside of its own local scope. Common examples include:
               • Changing the value of an external variable or mutating the original array.
               • Logging text to the console (console.log).
               • Making a network request or saving data to a database.
               let total = 0;
               const numbers =;
               // BAD PRACTICE: Modifying an outside variable ('total') inside map()
               const doubled = numbers.map(num => {
               total += num; // <-- This is a side effect!(hard predictablity and debugging)
               return num * 2;
               });
      -filter numbers.filter(num=>(num%2 ===0))
      -reduce numbers.reduce((acc,el,i,arr) => {},0) 0=acc initial value,first el is acc def val 
      -arr.map.filter.reduce chain methods but ony if it returns an arr
      -dont overuse chaining affect performance
      -bad practice to use reverse/slice in chaining..

   find,findIndex,some,every
      -find returns first el statisfy condition.. filter return all el and new arr
         -find a tour by id return undefined no match
      -findIndex returns the index.. both find and findIndex have index and arr access in cb
       return -1 no match
      -includes test for equality.. return boolean
      -some uses condition.. positive number or num >500
      -every if all el satisfy condition..console.log([].every(x => x > 0)) -- true
      -flat(level) default 1.. flatten arr no mutation...flat(Infinity)..everylevel
      -flatMap(mapcallback).. returns  flatten arr but one level only 
      -sort() mutates arr.. convert to string and do sorting sort((a,b) =>a-b ) ascending b-a desc num.slice().sort().. to use copy
      -const isEqualarr = function (a, b) {
       return a.length === b.length && a.every((el, i) => el === b[i]);
       };

   programatically create array
      const x= new Array(2) empty arry with length 2
      -fill mutates arr fill(3) fill(3,inital,end)
      -Array.from const naturalTen = Array.from({ length: 10 }, (_, i) => i + 1);(curr,i) '_'throw value
      -queryselectorAll returns nodelist use .from to conv to arr 
   
   es2023 new arr methods
       Mutating	Non-mutating
       sort()	   toSorted() same a-b/b-a for numbers
       reverse()	toReversed()
       splice()	toSpliced()
       arr[i] = x with(i, x) if no i RangeError

Numbers, Dates, Intl and Timers
   Numbers
      -numbers all floting point(2 ===2.0).. base 2(0 1) (.1 diff like .333 in base 10)(.1+.2-.3000..4)
      -Number('33').. +'33' Number.parseInt('30px',10) parseFloat('2.5rem') isNaN() isfinite() to check number or not isInteger()
      -Math.sqrt ** 2**2 = 4 math.max(1,8,9) 9.. min math.PI
      -.random * 6 .trunc -integer .round nearest num use .floor
      -3.5tofixed(3)-3.500.. % oper remainder
      -bigInt js represent 64 console.log(2**53-1); BigInt() typeof 56n->bigint
   
   date and time 
      -create date 1.const now = new Date() -ostime 
      -2.new date('mar 14 1932') is obj has methods .getFullyear .getmonth month 0-based
      .isoString() also setFullyear()
      -Intl namespace obj..provide lang sensitive string comparison date time format 
      -const deutschNow = new Intl.DateTimeFormat("de-DE",options).format(now);
      -console.log("India :", new Intl.NumberFormat("en-IN",{style:'unit',unit:'kilogram'/currency}).format(num));
      namespace:toolbox Intl,Math constructor:tool Date,Array
      -Capitalized name + typeof === "object" (Math, JSON, Intl, Reflect, Atomics) → Toolbox (Namespace)
      -Capitalized name + typeof === "function" (Date, Array, Object, Promise, Symbol, Map, Set) → Tool (Constructor / Factory)
      -const timerID = setTimeout(callback,timemillsec,argumentstocallback)  clearTimeout(timerID);
      const intervalID = setInterval(callback,timemillsec,argumentstocallback)  clearInterval(timerID);
      
Object-Oriented Programming (OOP) With JavaScript
   -OOP general
      -paradigm(how code is organized)
      -use objs to model realworld(user) or abstract features(html compo)
      -data and behaviour in single block
      -in oops obj are self contained blocks of code
      -objs are building blocks and interact with one another
      -interaction using public(api):methods that code outside of obj use to communicate with obj
      -oops dev to flexible and easy to maintain code (avoid spagetti code)
      -functional progr another paradigm (avoid spagetti code)
      -both oops and funct paradigm are for humans to read understand organize maintain and expand(code) and  features..
   traditional oops
      -class(blueprint) has prop and behaviour eg class User{name,email,password,login(),sendmsg()} const troy = new User().. troy is an instance of class.. many instances from one class
   4 fundamental principle of oops(AEIP)
      Abstraction 
         -hide low level details from the user eg(addEventListener),highlevl lang,
      Encapsulation 
         -keep some props and methods private not accessible from outside class
      Inheritance
         -user and admin have lot of common prop and method so to avoid duplicate code
         -user class(parent) and admin(child) class inherit from user class
       Polymorphism
         -a child class can override some methods from its parent class
   OOP in js
      -objs are linked to a prototype obj
      -prototype inheritance:the prototype contains the methods that are accessible to all objs linked to the prototype
      -behaviour is delegated to the linked prototype object
      -const num=[1,2,3] num.map ==> from Array.prototype.map()
      -Array.prototype is the prototype of all array objs in js
   3 ways of implementing prototype inheritance in js
      1.constructor function
         -create obj from func
         -this how built-in objs like arr,set,map implemented
      2.ES6 class
         -class keyword
         -syntax sugar bts use constructor func
         -Es6 class doesnot behave like traditional class 
      3.Object.create()
         -easy and straightforward way of linking obj to prototype obj
   constructor function
      -just a regular function diff is use new operator to call the func 
      -can be function exp or dec no arrow fuct bcs need this 
      -use Capital letter for constructor func convention

      4steps
         1.new {} created
         2.func called with this={}
         3.{}--linked to prototype
         4.func automatically return {} 
      -the new objs created from person are instances 
      -dont create methods on constructor bcs all instances will have copy of it
      -use Person.prototype.calcAge now all Person instances with get acess to calcAge method (but not copies of code in inst)
      -Person.prototype is a obj
      -console.log(troy.__proto__ === Person.prototype);
      -console.log(Array.prototype.isPrototypeOf([4, 5, 6]));
      -can also set property on Person.prototype too
      -Person.prototype.species = "homo sapiens";
      -troy.hasOwnProperty("species")will be false
      -console.log([1, 2].__proto__.__proto__.__proto__);null
   ES6 classes
      -class can be declaration or expression (special func)
      -class Person {
         constructor(firstName, birthYear) {
            this.firstName = firstName;
            this.birthYear = birthYear;
         }
         calcAge() {
            return 2037 - this.birthYear;
         }
         }
      -methods are on Person.prototype 
      -syntax sugar work with constructor bts console.log(troy.__proto__ === Person.prototype);still true
      -looks nice as one code block instead of .prototype
      -class are not hoisted(hoisted but unintialized)
      -class first class citizen
      -class exec always in strict mode
      
      setter and getter
       -set and get on obj literal and class
       -use to get or set on class can do data validation
       -set fullname(name){logic _fullname=name} get fullname(){this._fullname} objins.fullname,
      
      static method
         -Array.from eg not attached to prototype but to constructor
         -Person.hey =function(){} not availabe on inst in class===> static hey(){}

      Object.create
         -create a literal proto PersonProto
         -const PersonProto = {
                  calcAge() {
                     console.log(2037 - this.birthyear);
                  },
                  };
                  const abed = Object.create(PersonProto);
                  abed.name = "abed";
                  abed.birthyear = 1990;
                  abed.calcAge();
         -least used way 
      
      inheritance
      1.
      -using constructor 
      const Student =function(fullname,birthYear,course){
           Person()--this undefined
           Person.call(this,fullname,birthYear)
      }
      Student.prototype = Object.create(Person.prototype)// not directly 
      also  Student.prototype.__proto__ =Person.prototype dont mutation and slow 
      class Student extends Person does bts Object.setPrototypeOf(Student.prototype, Person.prototype);
      2.
       class Person{} same 
       class Student extends Person{
             constructor(fullname,birthYear,course){
               super(fullname,birthYear);
               this.course =course;
             }
            }
      3
         const StudentProto = Object.create(PersonProto)
         const ray=Object.create(StudentProto)
Encapsulation in classes
      -deposit(val){this.movements.push(val)} withdraw(val){this.deposit(-val)}
      -deposit and withdraw are API used to intreact with Account class
      -#before method or prop to make it private 
      -acc.deposit(100).withdraw(50).requestloan(1000).withdraw(500) return this at end of methods for chaining to work

Mapty app geolocation and external lib
   -leaflet lib,geolocation from naviagtor
   -done using class inheritance this new call 
   -can also be done procedurally

Asynchronous JavaScript_ Promises, Async_Await and AJAX
   Synchronous code
      -most code is sync
      -sync code exec line by line
      -each line of code waits for the previous line to finish
      -long running operation(eg.alert) block code execution
   Asynchronous code
      -Asynchronous code is exec after task that runs in background finishes 
      -Asynchronous code is non-blocking
      -execution doesnt wait for async task to finish (eg,timer with call back)
      -callback func alone doesnot make code async (eg:callbackFn in timer async )
           -callbackFn in arr.map sync 
      const img =doc.get(); img.src=portrait.jpg(async) img.addEventListener('load',callbackFn)
      -addEventListener doesnot auto make code async
   AJAX Asynchronous javascript and XML
      -allow to communicate with remote webservers in asnc way
      -API piece of software used by other piece of software in order to allow apps to talk to each other
      -API eg: DOM api,WEB api,geolocation api,own class api
      -online api-that we can build ourselves 3rd party api(weather,currency conver data)
            -no XML data format now most api provide JSON format like js obj but with keys in double quotes {
                           "tourId": "1234",
                           "price": 499,
                           "isAvailable": true
                     }
                  -{
                        "name": "Ravi",
                        "age": 28,
                        "isDeveloper": true,
                        "address": {
                           "city": "Chennai",
                           "pin": 600001
                        },
                        "skills": ["JavaScript", "HTML", "CSS"],
                        "middleName": null
                  }
      -const request=new XMLHttpRequest()
      -request.open('GET',URL) .. Public api auth,https,cors(yes/unknown)
      -req.send() req.addEventListener('load',callback{
                  const request1=new XMLHttpRequest() -- bcs want to control order how data arrive
               }) .. callback hell.. to solve Promises
      -const req = fetch('url') req-is a promise
   Promises
      -an obj used as a placeholder for a future result of an async operation
      or
      -a container for a future value 
      analogy:lottery ticket its a promise of money--lottery draw async --if correct money 
     -we no longer need to rely on events and callback passed into async func to handle asynchronous results
     -chain promises and escape call back hell
   Promise Lifecycle
      -at start pending state --- settled
                              fullfilled(data)  vs rejected(user off line)
      -we can handle these states in our code
      -after fullfilled or rejected promise remains the same forever
      -build promise(fetch doesit or new Promise)--consume promise(mostly done)
   Consuming Promises 
      -fetch(url).then(res=>res.json()).then((data) => console.log(data)) .json() is async and return promise
      -to chain promise return new fetch then chain .then
      -can use err as second arg in .then(res) or use .catch() at last
      -finally() will be called always [eg.hide loading spinner]
   Building a  simple Promise
            -const lotteryPromise = new Promise(function (resolve, reject) {
               setTimeout(() => {
                  if (Math.random() * 1 >= 0.5) {
                     resolve("you won the lottery");
                  } else {
                     reject("you just wasted your money");
                  }
               }, 2000);
               console.log("lottery number draw...");
               }); //building 
               lotteryPromise
               .then((res) => console.log(res))
               .catch((err) => {
                  return console.error(err);
               });//consuming promise

               //promisifying setTimeout
            const wait = function (seconds) {
            return new Promise(function (resolve) {
               //timer never reject so no second para
               setTimeout(resolve, seconds * 1000);
            });
            };
            wait(1)
            .then(() => {
               console.log("1 second passed");
               return wait(1);
            })
            .then(() => {
               console.log("2 seconds passed");
               return wait(1);
            })
            .then(() => {
               console.log("3 seconds passed");
               return wait(1);
            })
            .then(() => {
               console.log("4 seconds passed");
               return wait(1);
            });
      -directly resolve or reject 
            Promise.resolve("resolved").then((x) => console.log(x));
            Promise.reject(new Error("crashed")).catch((x) => console.error(x));
   Async_Await
         const catchAsync = function (fn) {
            return function (...args) {
               return fn(...args).catch((err) => {
                  console.error("Caught an error:", err.message);
               });
            };//a design pattern for readability instead of numerous try_catch blocks

            };
            const getCatBreeds = catchAsync(async function () {
            const res = await fetch("https://catfact.ninja/breeds");
            if (!res.ok) throw new Error(`HTTP Error: ${res.status}`);
            const result = await res.json();
            result.data.forEach((cat) => console.log(cat.breed));
            });
            getCatBreeds();
            -fetch() only rejects on network failures (e.g., offline), not on HTTP error statuses like 404 or 500. Checking res.ok ensures HTTP errors trigger your .catch() block.
            -an async function always returns a promise, and await pauses only that function, not the whole program
   Async IFEE    
                  (async function () {
                   const catBreeds = await getCatBreeds();
                  console.log(catBreeds);
                   })(); // if getCatBreeds returns data 
                   //use await directly.. await is only valid in async functions and the top level bodies of modules  so i needed iffe
   Promises in parallel
      -getThreeCapitals('usa','germany','uk')-- await 3 times will run one after other
      -use Promise.all([p1,p2,p3]) returns a promise data =await Promise.all([p1,p2,p3])
      -one promise rejected it shortcircuits and return the rejected p
   Promise combinators race allSettled,any
      -Promise.race([p1,p2,p3]).. which promise settled(rej/full) wins the race
      -Promise.race([p1,timer(sec)]).. timer =return new Promise.. so if p1 taken longer that sec it will lose race and timer wins
      -Promise.allSettled([p1,p2,p3]).. returns arr of all promises and their values vs .all shortcircuits if one gets rejected
      -Promise.any([p1,p2,p3]).. returns first fulfilled promise.. AggregateError all rejected
  Newer additions
      -Promise.withResolvers(),Promise.try(),Array.fromAsync()