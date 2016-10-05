This is only a small sample of the complete advance algorithm section and what code I used to solve them.

### Exact Change 

Design a cash register drawer function checkCashRegister() that accepts purchase price as the first argument (price), payment as the second argument (cash), and cash-in-drawer (cid) as the third argument.


    var bank = {
        "PENNY": 0.01,
        "NICKEL": 0.05,
        "DIME": 0.10,
        "QUARTER": 0.25,
        "ONE": 1.00,
        "FIVE": 5.00,
        "TEN": 10.00,
        "TWENTY": 20.00,
        "FIFTY": 50.00,
        "HUNDRED": 100.00
    };

    function checkCashRegister(price, cash, cid) {
    var change = cash - price;
    var cidMap = new Map(cid.reverse());
    
    // check function
    var total = 0;
    cidMap.forEach(function (value) {
        total += value;
    });
    if (change > total ) {
        return "Insufficient Funds";
    } else if (change == total) {
        return "Closed";
    }
    
    // creates original map for starting values
    cidMap.forEach(function (value,key,map) {
        while (bank[key] <= change && value > 0 && change - bank[key] >= 0) {
            value -= bank[key];
            
            map.set(key, value);
          
            change -= bank[key];
            //rounds the change to print correctly or match correctly
            change = Math.round(change * 100) / 100;           
        }
    });
    
    // creates new map to compare
    var originalMap = new Map(cid.reverse());
    var changeArr = [];
    cidMap.forEach(function (value,key,map) {
      
        if (map.get(key) != originalMap.get(key)) {
          
            newValue = originalMap.get(key) - value;
          
            newValue = Math.round(newValue * 100) / 100;
          
            changeArr.push([key, newValue]);
        }
    });
    
    //return array of change or error msg
    if (change > 0) {
        return "Insufficient Funds";
    } else {
        return changeArr;
    }
}

**Review by Me**

Difficulty: 4/5 ****

Thoughts by me

At first I mapped each change to its own constant. Then I checked the cash register to see if the amount given can be  satisfied.  I create a new map for the cash I have in the register given in the initial state.  I compare the maps' totals to see if I can give back the change required by the state.

Test String

checkCashRegister(19.50, 20.00, [["PENNY", 1.01], ["NICKEL", 2.05], ["DIME", 3.10], ["QUARTER", 4.25], ["ONE", 90.00], ["FIVE", 55.00], ["TEN", 20.00], ["TWENTY", 60.00], ["ONE HUNDRED", 100.00]])


### Inventory Update 

Compare and update the inventory stored in a 2D array against a second 2D array of a fresh delivery. Update the current existing inventory item quantities (in arr1). If an item cannot be found, add the new item and quantity into the inventory array. The returned inventory array should be in alphabetical order by item.

    function updateInventory(arr1, arr2) {
    // All inventory must be accounted for or you're fired!
      function sorter(a,b){
    return a[1] > b[1];
      }
       if(arr1.length === 0){
        arr1 = arr2;
        arr1.sort(sorter);
        return arr1;
      }
  
    for(var i = 0; i< arr2.length;i++){
      for(var k = 0; k<arr1.length; k++){
        if(arr2[i][1] == arr1[k][1]){
          arr1[k][0] += arr2[i][0];
          break;
        }
        else if(k == arr1.length -1){
          arr1.push([arr2[i][0],arr2[i][1]]);
          break;
        }
      }
    }
  
      arr1 = arr1.sort(sorter);
      return arr1;
    }


**Review by Me**

Difficulty: 3/5 ***

Thoughts by me

First i checked if the inventory is empty, and if it is, just make the new inventory into the inventory and sort it.  If the first array is not empty, I used a double loop to check each item and the number of it in the item to update the first array.  At the very end i sort the inventory before returning it

Test String
updateInventory([[21, "Bowling Ball"], [2, "Dirty Sock"], [1, "Hair Pin"], [5, "Microphone"]], [[2, "Hair Pin"], [3, "Half-Eaten Apple"], [67, "Bowling Ball"], [7, "Toothpaste"]])


