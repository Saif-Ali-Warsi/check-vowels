# Vowel Counter Utility (String Iteration & Lookup)

A practical JavaScript function that iterates through an input string to count and return the total number of vowels present, handling both lowercase and uppercase characters.

## 🚀 Purpose

Text parsing and character filtering are core components of data sanitation, string validations, and algorithmic problem-solving. This exercise demonstrates how to systematically search strings, cross-reference characters against a predefined lookup set, and maintain an accumulator count.

## 💻 Code Example

```javascript
function countVowels(str) {
  let count = 0;

  const vowels = "aeiouAEIOU";

  for (let i = 0; i < str.length; i++) {
    if (vowels.includes(str[i])) {
      count++;
    }
  }
  return count;
}

console.log(countVowels("Good Evening.."));
// Expected Output: 5 (o, o, E, e, i)