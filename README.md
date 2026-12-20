# Next_word_prediction
Next word prediction using python
sentences = [
    "I love machine learning",
    "I love python programming",
    "I love artificial intelligence",
    "Python is easy to learn",
    "Python is a programming language"
]

def predict_next_word(text):
    words = text.lower().split()
    last_word = words[-1]

    predictions = []

    for sentence in sentences:
        sentence_words = sentence.lower().split()

        for i in range(len(sentence_words) - 1):
            if sentence_words[i] == last_word:
                predictions.append(sentence_words[i + 1])

    if predictions:
        return max(set(predictions), key=predictions.count)
    else:
        return "No prediction found"

user_text = input("Enter a sentence: ")

print("Predicted Next Word:",
      predict_next_word(user_text))
