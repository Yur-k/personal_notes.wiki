# Extract and edit using Bash scripts
Continuing your work for the Bulgarian soccer league - you need to do some editing on the data you have. Several teams have changed their names so you need to do some replacements.

You will need to create a Bash script that makes use of `sed` to change the required team names.

> * `sed` has the format `s/pattern/change/g` where the pattern is replaced with change.  
> * Piping uses the `>` operator.  
> * Running a Bash script is done using the command bash `script.sh`.

# Arguments

Echo the first and second ARGV arguments  
`echo $1`  
`echo $2`  

Echo out the entire ARGV array  
`echo $@`  

Echo out the size of ARGV  
`echo $#`  

# Examples:
## Temperature calculator
> `# Get first ARGV into variable`  
> `temp_f=`  

> `# Subtract 32`  
> `temp_f2=$(echo "scale=2; $temp_f - 32" | bc)`  

> `# Multiply by 5/9`  
> `temp_c=$(echo "scale=2; $temp_f2 * 5 / 9" | bc)`  

> `# Print the celsius temp`  
> `echo $temp_c`  

## Arrays:
### Array  
> ` capital_cities=("Sydney" "Albany" "Paris")`  

> ` Print out the entire array`  
> ` echo ${capital_cities[@]}`  

> ` Print out the array length`  
> ` echo ${#capital_cities[@]}`  

### Associative array
> `declare -A model_metrics`

Add the key-value pairs   
> ` model_metrics["model_accuracy"]=98`  
>  `model_metrics[model_name]="knn"`  
>  `model_metrics[model_f1]=0.82`  

### Declare associative array with key-value pairs on one line
`declare -A model_metrics=([model_accuracy]=98 [model_name]="knn" [model_f1]=0.82)`

Print out the entire array  
`echo ${model_metrics[@]}`  

Print out just the keys  
`echo ${!model_metrics[@]}`  

# If
Extract Accuracy from first ARGV element

> `accuracy=$(grep Accuracy  | sed 's/.* //')`  

Conditionally move into good_models folder

> `if [ $accuracy -ge 90 ]; then`  
>     `mv  good_models/`  
> `fi`  

Conditionally move into bad_models folder

> `if [ $accuracy -lt 90 ]; then`  
>     `mv  bad_models/`  
> `fi`  

# for loop

Create a FOR statement on files in directory

> `for file in robs_files/*.py`  
> `do  `  
>     `Create IF statement using grep`  
>     `if grep -w 'RandomForestClassifier' $file ; then`  
>         `Move wanted files to to_keep/ folder`  
>         `mv $file to_keep/`  
>     `fi`  
> `done`  

# Case
> `Create a CASE statement matching the first ARGV element`  
> `case  in`  
>   `# Match on all weekdays`  
>   `Monday|Tuesday|Wednesday|Thursday|Friday)`  
>   `echo "It is a Weekday!";;`  
>   `# Match on all weekend days`  
>   `Saturday|Sunday)`  
>   `echo "It is a Weekend!";;`  
>   `# Create a default`   
>   `*)`  
>   `echo "Not a day!";;`  
> `esac`  


#  Functions

> `# Create a function with a local base variable`  
> `function sum_array () {`  
>   `local sum=0`  
>   `# Loop through, adding to base variable`  
>   `for number in "$@"`  
>   `do`  
>     `sum=$(echo "$sum + $number" | bc)`  
>   `done`  
>   `# Echo back the result`  
>   `echo $sum`  
>   `}`  
> `# Call function with array`  
> `test_array=(14 12 23.5 16 19.34)`  
> `total=$(sum_array "${test_array[@]}")`  
> `echo "The total sum of the test array is $total"`  