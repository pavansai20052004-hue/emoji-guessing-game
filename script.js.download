 const emojiButton=document.querySelectorAll(".emoji-btn");
 const randomEmojiDisplay=document.getElementById("random-emoji");
 const resultMessage=document.getElementById("result-message");
 const playButton=document.getElementById("play-btn");

 const emojis=['😃','😂','😍','😡','😭'];
 let randomEmoji=getRandomEmoji();

 function getRandomEmoji(){
    const randomIndex=Math.floor(Math.random()*emojis.length);
    return emojis[randomIndex];
 }

  function handleEmojiguess(event){
   const  userGuess=event.target.textContent;
   if(userGuess===randomEmoji){
    resultMessage.textContent="Congratulations! You guessed it right!";
    resultMessage.style.color="green";
   } else{
    resultMessage.textContent=`Wrong guess! The correct emoji was ${randomEmoji}`;
    resultMessage.style.color="red";
   } 
   randomEmojiDisplay.textContent=randomEmoji;
    playButton.style.display="inline-block";
    emojiButton.forEach((button)=>{
        button.disabled=false
    });


}
function resetGame(){
    resultMessage.textContent="";
    playButton.style.display="none";
   
    randomEmoji=getRandomEmoji();
    randomEmojiDisplay.textContent="❓";

    emojiButton.forEach((button)=>{
        button.disabled=false;
    });


}

emojiButton.forEach((button)=>{
    button.addEventListener("click",handleEmojiguess);
});

playButton.addEventListener("click",resetGame);