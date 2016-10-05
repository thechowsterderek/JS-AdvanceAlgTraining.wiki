Welcome to the JS-AdvanceAlgTraining wiki!


`//a way to keep track what each object is worth`
`var bank = {`
    `"PENNY": 0.01,`
    `"NICKEL": 0.05,`
    `"DIME": 0.10,`
    `"QUARTER": 0.25,`
    `"ONE": 1.00,`
    `"FIVE": 5.00,`
    `"TEN": 10.00,`
    `"TWENTY": 20.00,`
    `"FIFTY": 50.00,`
    `"HUNDRED": 100.00`
`};`

`function checkCashRegister(price, cash, cid) {`
    `var change = cash - price;`
    `var cidMap = new Map(cid.reverse());`
    
    `// check function`
    `var total = 0;`
    `cidMap.forEach(function (value) {`
        `total += value;`
    `});`
    `if (change > total ) {`
        `return "Insufficient Funds";`
    `} else if (change == total) {`
        `return "Closed";`
    `}`
    
    `// creates original map for starting values`
    `cidMap.forEach(function (value,key,map) {`
        `while (bank[key] <= change && value > 0 && change - bank[key] >= 0) {`
            `value -= bank[key];`
            
            `map.set(key, value);`
          
            `change -= bank[key];`
            `//rounds the change to print correctly or match correctly`
            `change = Math.round(change * 100) / 100;           `
        `}`
    `});`
    
    `// creates new map to compare`
    `var originalMap = new Map(cid.reverse());`
    `var changeArr = [];`
    `cidMap.forEach(function (value,key,map) {`
      
        `if (map.get(key) != originalMap.get(key)) {`
          
            `newValue = originalMap.get(key) - value;`
          
            `newValue = Math.round(newValue * 100) / 100;`
          
            `changeArr.push([key, newValue]);`
        `}`
    `});`
    
    `//return array of change or error msg`
    `if (change > 0) {`
        `return "Insufficient Funds";`
    `} else {`
        `return changeArr;`
    `}`
`}``