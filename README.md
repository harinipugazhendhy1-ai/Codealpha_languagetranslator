# Codealpha_languagetranslator
Language Translator is a React.js application that translates text between different languages using the Google Translate API. It allows users to enter text, choose source and target languages, and instantly view translated results. The project demonstrates React Hooks, API integration, state management, and dynamic user interaction.




import React, { useState } from "react";

function Translator() {
  const [inputText, setInputText] = useState("");
  const [translatedText, setTranslatedText] = useState("");
  const [sourceLang, setSourceLang] = useState("auto");
  const [targetLang, setTargetLang] = useState("en");

  const handleTranslate = async () => {
    try {
      const response = await fetch(
        `https://translate.googleapis.com/translate_a/single?client=gtx&sl=${sourceLang}&tl=${targetLang}&dt=t&q=${encodeURIComponent(
          inputText
        )}`
      );
      const data = await response.json();
      setTranslatedText(data[0][0][0]);
    } catch (error) {
      console.error("Translation error:", error);
    }
  };

  return (
    <div style={{ padding: "20px", fontFamily: "Arial" }}>
      <h2>🌐 Language Translator</h2>
      <textarea
        rows="4"
        cols="50"
        placeholder="Type text here..."
        value={inputText}
        onChange={(e) => setInputText(e.target.value)}
      />
      <br />
      <label>
        Source Language:
        <input
          type="text"
          value={sourceLang}
          onChange={(e) => setSourceLang(e.target.value)}
          placeholder="auto"
        />
      </label>
      <br />
      <label>
        Target Language:
        <input
          type="text"
          value={targetLang}
          onChange={(e) => setTargetLang(e.target.value)}
          placeholder="en"
        />
      </label>
      <br />
      <button onClick={handleTranslate}>Translate</button>
      <h3>Translated Text:</h3>
      <p>{translatedText}</p>
    </div>
  );
}

export default Translator;
