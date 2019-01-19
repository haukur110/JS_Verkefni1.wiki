1. Null og undefined gera mest allt það sama en betra er að nota undefined. Null þíðir tómt eða innihaldslaust
   á meðan undefined þýðir ekkert value og innihaldslaus.

2. 'use strict' er notað til að sjá allar villur og láta ekkert komast framhjá okkur þegar við keirum kóðan.

3. 'var' er alltaf global, þótt þú hefur það innan slaufusviga. 'let' betra að nota því það getur verið local.
   'const' er notað þegar þú villt ekki breyta value-inu.

 4. 
     for (i=9; i > 0; i--){
	 console.log("hello " + i);
     }

5.
     var add = (2, 5) => 2 + 5;

     function add(2, 5){
        return 2 + 5;
     }

     var add = function(a, b) {
        return 2 + 5;
     };

6.

7. Það byrtist 1 því við breittum "a" in í function og kölluðum svo á það út fyrir functionið þar sem það var ekki búið
   að breitast. en ef maður kallar á það inn í functioninu þá myndi það vera 10.

8.

	var test = [12, 929, 11, 3, 199, 1000, 7, 1, 24, 37, 4,
 19, 300, 3775, 299, 36, 209, 148, 169, 299,
 6, 109, 20, 58, 139, 59, 3, 1, 139
];

	test.forEach(function(number)
{
    
		if (number % 3 === 0)
{
        
			number = number + 100
        
			console.log(number);
    
			}
    
    
		else
{
        
			console.log(number);
    
		     }
    

	});

10. 
    for (i=9; 9>=1; i--){
	 console.log("hello " + i);
     }