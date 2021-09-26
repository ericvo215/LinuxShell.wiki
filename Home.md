Welcome to the LinuxShell wiki!

# Bash
## Echo, Loops, Compare, Conditions, Arithmetic Operations
`for n in {1..99..2}
do 
    echo $n
done` (counting by 2)

`read varname
echo "Welcome $varname"` (echo an inputted name)

`for n in {1..50}
 do echo $n 
done` (looping)

`read x
read y
echo $((x+y))
echo $((x-y))
echo $((x*y))
echo $((x/y))` (output operation results)

`#!/bin/bash
read x 
read y 
if (( $x > $y )); then
    echo 'X is greater than Y'
elif (( $x < $y )); then
    echo 'X is less than Y'
else 
    echo 'X is equal to Y'
fi` 

`read x 
if [[ $x == 'Y' || $x == 'y' ]]; then
    echo "YES"
elif [[ $x == 'N' || $x == 'n' ]]; then
    echo "NO"
fi`

`read x 
read y 
read z 
if [[ $x == $y && $x == $z ]]; then 
    echo "EQUILATERAL"
elif [[ $x != $y && $x != $z && $y != $z ]]; then
    echo "SCALENE"
else
    echo "ISOSCELES"
fi`

`printf "%.3f" $(bc -il)`


# Text Processing
## Cut
`while read line
do
    echo $line | cut -c3
done` (print char pos. 3)

`while read line
do 
    echo $line | cut -c2,7
done`(print char pos. 2 and 7)

`while read line
do
    echo $line | cut -c2-7
done` (print char pos. 2 through 7)

`while read line
do
    echo "$line" | cut -f -3
done` (Delimited file. Print first three column)

`while read line
do
    echo $line | cut -c13-
done` (print pos. 13 to the end)

`cut -d ' ' -f-3` (print first three word. Delimiter separated by ' ')

## Head/Tail/TR
`head -20` (print first 20)

`head -c20` (print first 20 char)

`head -22 | tail -11` (print char from 11-22 pos.)

`tail -20`(print last 20)

`tail -c20` (print last 20 char)

`tr "()" "[]"` (Output the text with all parentheses and replaced with box brackets)

`tr -d a-z` (Delete all the lowercase characters in the given block of text.)

`tr -s ' '` (Replace all sequences of multiple spaces with just one space.)

## Sort

`sort`, `sort -n`, `sort -n -r`, `sort -rnk2 -t$'\t''`, `sort -nk2 -t$'\t'`, `sort -rnk2 -t$'|'`

## Uniq

`uniq`, `uniq -c | cut -b7-`, `uniq -ic|cut -c7-`, `uniq -u`

## Paste

`paste -d';' -s`, `paste -d';' - - -`, `tr '\n' '\t'`

# Arrays in Bash

## Read, Slice, Filter, Concatenate, Display, Count, Remove

`a=($(cat))
echo ${a[@]}` (reads array)

`arr=($(cat))
echo ${arr[@]:3:5}` (sliced portion of the array)

`arr=($(cat))
total=("${arr[@]}" "${arr[@]}" "${arr[@]}")
echo ${total[@]}` (Repeat an array 3 times)

`a=($(cat))
echo ${a[3]}` (Display element at index 3)

`arr=($(cat))
echo ${#arr[@]}` (Display how many elements in an array)

`arr=($(cat))
echo ${arr[@]/#[A-Z]/.}
` (The first capital letter of each name has been replaced with a '.'

`arr=($(cat))
echo ${arr[@]/*[aA]*/}` (Output elements without 'a' or 'A')

# Grep, Sed, Awk

`grep -iw -e "the" -e "that" -e "then" -e "those"` (output lines with at least one of the words)

`grep -iwv "that"` (display lines without 'that') 



















