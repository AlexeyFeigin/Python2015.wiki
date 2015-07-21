Copy the following into a file named 'commodities.csv'.

```
Firm ID,Commodities
firm0,"diamond, bauxite, silver, mineral sands"
firm1,"copper, coal, nickel, bauxite, gold, diamond"
firm2,"iron ore, bauxite, silver, coal"
firm3,"gold, coal, diamond, bauxite"
firm4,"copper, diamond, iron ore, silver"
firm5,"bauxite, mineral sands, lead and zinc, nickel, silver"
firm6,"coal, iron ore, diamond, lead and zinc, mineral sands, bauxite, copper, nickel, gold"
firm7,"copper, lead and zinc, nickel"
firm8,"mineral sands, iron ore"
firm9,"mineral sands, nickel, bauxite, diamond, copper, iron ore, gold"
firm10,"iron ore, diamond"
firm11,"copper, lead and zinc, bauxite, diamond, iron ore, mineral sands, nickel, coal"
firm12,"lead and zinc, iron ore, diamond, coal, gold, mineral sands, silver"
firm13,"bauxite, diamond"
firm14,"silver, gold, copper, iron ore"
firm15,"iron ore, lead and zinc"
firm16,"diamond, iron ore, lead and zinc, bauxite"
firm17,"gold, diamond, iron ore, mineral sands, lead and zinc"
firm18,"silver, diamond, nickel, coal"
firm19,"copper, silver, iron ore"
firm20,"coal, silver, mineral sands, nickel, gold, copper"
firm21,"coal, copper, iron ore, nickel"
firm22,"nickel, diamond, silver"
firm23,"mineral sands, nickel, iron ore, bauxite, silver, gold, lead and zinc, copper, coal"
firm24,"silver, mineral sands, bauxite, nickel, coal"
firm25,"gold, iron ore, bauxite, mineral sands, diamond, nickel, copper, silver"
firm26,"nickel, bauxite"
firm27,"mineral sands, diamond, bauxite, gold, lead and zinc"
firm28,"lead and zinc, bauxite, coal, silver"
firm29,"iron ore, nickel, diamond, lead and zinc, mineral sands, copper, gold, coal, silver"
firm30,"copper, nickel, iron ore, mineral sands, lead and zinc, gold, coal, diamond, bauxite"
firm31,"silver, gold, bauxite, lead and zinc, copper, nickel, iron ore, diamond, coal, mineral sands"
firm32,"mineral sands, copper, diamond, bauxite, iron ore, silver, nickel, lead and zinc, gold, coal"
firm33,"iron ore, gold"
firm34,"coal, copper, lead and zinc"
firm35,"mineral sands, bauxite, silver, coal, lead and zinc"
firm36,"bauxite, coal, silver, gold, copper"
firm37,"gold, diamond, copper, lead and zinc, bauxite, coal"
firm38,"nickel, diamond, bauxite, coal, copper, mineral sands, iron ore, gold"
firm39,"nickel, bauxite, silver, lead and zinc, diamond, mineral sands, gold"
firm40,"copper, iron ore, silver, coal, mineral sands"
firm41,"mineral sands, diamond, gold, bauxite"
firm42,"nickel, iron ore, bauxite, copper"
firm43,"gold, coal, diamond, mineral sands"
firm44,"lead and zinc, mineral sands, silver, copper, bauxite, coal, iron ore, diamond, nickel"
firm45,"diamond, bauxite, gold"
firm46,"mineral sands, copper"
firm47,"coal, nickel, gold, iron ore, copper, lead and zinc, silver, mineral sands"
firm48,"iron ore, silver, copper, nickel"
firm49,"mineral sands, silver, diamond, lead and zinc, copper, bauxite, gold, coal, nickel, iron ore"
firm50,"iron ore, mineral sands, coal"
firm51,"nickel, diamond"
firm52,"gold, silver, nickel, bauxite, iron ore, copper, coal, mineral sands, lead and zinc, diamond"
firm53,"lead and zinc, mineral sands, gold"
firm54,copper
firm55,"gold, nickel"
firm56,"bauxite, gold, lead and zinc, diamond, copper, mineral sands, nickel"
firm57,"lead and zinc, copper, coal, nickel, gold, iron ore, bauxite, diamond"
firm58,"iron ore, bauxite, copper, mineral sands, coal"
firm59,"silver, diamond, iron ore, coal, bauxite"
firm60,"copper, diamond, mineral sands, iron ore, nickel"
firm61,"coal, bauxite"
firm62,"copper, iron ore"
firm63,lead and zinc
firm64,"silver, diamond, lead and zinc, coal"
firm65,copper
firm66,"lead and zinc, nickel, copper"
firm67,"silver, lead and zinc, gold, nickel, bauxite, mineral sands, diamond"
firm68,iron ore
firm69,"bauxite, lead and zinc, mineral sands, copper, coal, nickel, gold, silver, diamond"
firm70,nickel
firm71,"silver, iron ore, mineral sands, bauxite, coal, gold, diamond, nickel, lead and zinc, copper"
firm72,"mineral sands, gold, iron ore, silver, coal, lead and zinc, bauxite"
firm73,silver
firm74,"silver, mineral sands, diamond, copper"
firm75,"copper, gold, silver, mineral sands, lead and zinc, nickel, coal"
firm76,"mineral sands, diamond, lead and zinc, bauxite, coal, nickel, gold, copper, silver, iron ore"
firm77,"mineral sands, gold, nickel, iron ore, diamond"
firm78,"copper, iron ore, silver, gold"
firm79,"diamond, silver, nickel, coal, gold, mineral sands, bauxite, iron ore, copper, lead and zinc"
firm80,"bauxite, coal"
firm81,"iron ore, silver, diamond, gold, bauxite, coal"
firm82,"copper, gold, lead and zinc, coal, diamond, nickel, bauxite, silver, mineral sands, iron ore"
firm83,"lead and zinc, nickel, gold, iron ore, diamond, bauxite, mineral sands"
firm84,"coal, silver, gold, nickel, mineral sands, copper, diamond"
firm85,"nickel, bauxite, silver, iron ore, copper, coal"
firm86,"gold, silver, mineral sands, iron ore"
firm87,nickel
firm88,"diamond, bauxite, lead and zinc, mineral sands, copper, nickel, silver"
firm89,"diamond, silver, nickel, copper, lead and zinc, bauxite, mineral sands, gold, coal"
firm90,"gold, coal, silver, mineral sands, bauxite, copper, diamond, lead and zinc, iron ore"
firm91,"nickel, bauxite, lead and zinc, diamond, copper, silver, iron ore"
firm92,"nickel, iron ore, gold, copper, silver, coal, lead and zinc, mineral sands, bauxite, diamond"
firm93,"gold, iron ore, silver, mineral sands, bauxite, copper, lead and zinc, nickel, diamond, coal"
firm94,"copper, mineral sands, silver, bauxite, gold, lead and zinc"
firm95,"mineral sands, bauxite, gold, coal, copper, iron ore, silver, diamond, nickel"
firm96,"mineral sands, bauxite, iron ore"
firm97,"silver, iron ore, mineral sands, nickel, diamond, lead and zinc, copper, bauxite, gold, coal"
firm98,"copper, gold, diamond, silver, nickel, mineral sands, coal, lead and zinc"
firm99,bauxite
```

This file is in the comma separated values (CSV) file format. Open the file with Excel and inspect it.

The first column is an arbitrary unique firm identifier of a mining firm. The second column is the list of commodities that firm is mining, in order of importance.

Commodity formatting task:

1. Write a program to reformat the data into a different format:

   <table>
     <tr>
       <td>Firm ID</td> <td>Gold Rank</td> <td>Silver Rank</td> <td>...</td>
     </tr>
   </table> 

   E.g. the data for firm 1 above is

   <table>
     <tr>
       <td>Firm ID</td> <td>Commodities</td>
     </tr>
     <tr>
       <td>...</td> <td>...</td>
     </tr>
     <tr>
       <td>firm1</td> <td>copper, coal, nickel, bauxite, gold, diamond</td>
     </tr>
     <tr>
       <td>...</td> <td>...</td>
     </tr>
   </table> 

   So in the new format it will be something like:

   <table>
     <tr>
       <td>Firm ID</td> <td>Gold Rank</td> <td>Silver Rank</td> <td>Copper Rank</td> <td>Nickel Rank</td> <td>...</td>
     </tr>
     <tr>
       <td>...</td> <td>...</td> <td>...</td> <td>...</td> <td>...</td> <td>...</td>
     </tr>
     <tr>
       <td>firm1</td> <td>5</td> <td></td> <td>1</td> <td>3</td> <td>...</td>
     </tr>
     <tr>
       <td>...</td> <td>...</td> <td>...</td> <td>...</td> <td>...</td> <td>...</td>
     </tr>
   </table> 

2. Write a program to reformat the data back to the original format:

3. Use the program that compares files (from earlier) to see if the original file is the same as the file converted to the new format and back again.