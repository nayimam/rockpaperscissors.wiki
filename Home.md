# Welcome to the rockpaperscissors wiki!

The steps taken to make this project will be detailed below starting with the algorithm. This game will pit the user against the computer. The user will make a selection, while the computer's selection will be random. The reader will get a message telling them if they won or lost, and which combination made them lose.

# Algorithm

The player will select from rock, paper, and scissors and type their choice into the prompt.

The computer's selection will be made randomly from a list of rock, paper, and scissors.

The two choices will be compared, and based on a set of defined winning and losing pairs, a winner will be picked.

The user will get an alert telling them "You win/lose! Winning choice beats losing choice."


#Pseudocode

## For the first iteration, the game will have one round

Prompt the user to type in their selection. The selection will not be case sensitive, but it must be spelled correctly. The selection will be contained in the playerSelection variable. playerSelection will be a string.

The function, getComputerChoice will randomly return either rock paper or scissors. The returned answer will be placed in the computerSelection variable. computerSelection will be a string.

The function game() will take playerSelection and computerSelection as parameters. It will then cycle through an if/else or switch conditional statement to determine who the winner is. The winner will then receive an alert message informing them of the outcome. There will be two parts to the text. "Win" or "Lose" will be the result variable, and then "Paper"(playerSelection) "beats" "rock"(computerSelection) for example.  

`PROMPT --> playerSelection`

`getComputerChoice --> computerSelection`

`function game (playerSelection, computerSelection) {`

     `if playerSelection == 'rock' && computerSelection == 'scissors'`

         `result = 'win!'`

     `else if playerSelection == 'rock' && computerSelection == 'paper'`
         `result = 'lose!'`
     
     `else if .... for scissors and paper}`
     `if (result = 'win!') {`
         `winner = playerSelection`
         `loser =  computerSelection`}
      else {`
         `winner = computerSelection`
         `loser = playerSelection`}
 
     
`print(to user "You " + result! winner "beats" loser`)


# Second version: 5 rounds with a tally

##  Algorithm 
The final version of my initial, one-round game code works this way:

* Prompts player selection
* Puts the player selection string in all lowercase
* Creates the list of computer options
* Function to randomize the computer's choice
* Function to play a round of the game and determines if the user won
* Function to capitalize the first letter of the player and computer selection
* Function to report the results to the player

The next iteration of the game will be more complex.

I will need to use a for loop to play 5 rounds of the game, then keep a score, and report the final tally to the user. 

The second iteration should have fewer functions. The initial algorithm for a 5 round game of rock, paper, scissors is:

For loops 0-4 this single function playRound does the following
  The player is prompted and makes a choice between rock, paper, and scissors
  The computer choice is randomly generated
  Both words are formatted to have the first letter capitalized
  The two choices are compared in if/elseif statements
  Depending on the outcome, an alert is sent stating who won
  A counter is added to each time the player wins
  The counter's final value is the sole return

The second function uses an if/else to determine who won, then alerts the player of the final score






