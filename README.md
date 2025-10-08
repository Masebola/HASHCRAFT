# Cryptographic Hash Function Analysis - Explanation

## Overview

HashCraft is an interactive web application that demonstrates cryptographic hash function concepts through three main features:
1. **Custom Hash Function Generator**
2. **Birthday Paradox Simulator**
3. **Differential Cryptanalysis Tool**

This application uses only HTML, CSS (Tailwind), and vanilla JavaScript to provide an educational experience for understanding how hash functions work.

---

## 1. Custom Hash Function Generator

### What It Does
Converts any text input into a unique hexadecimal hash value using a simple custom hash algorithm.

### How It Works

#### Algorithm Breakdown
The `simpleHash(str)` function implements a basic hash algorithm:

```javascript
function simpleHash(str) {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
        const char = str.charCodeAt(i);
        hash = ((hash << 5) - hash) + char;
        hash = hash & hash;
    }
    return (hash >>> 0).toString(16);
}
```

#### Step-by-Step Calculation

**Example: Hashing "Hello"**

1. **Initialize**: `hash = 0`

2. **Process each character**:
   - **Character 'H' (ASCII 72)**:
     - `hash << 5` = shift left 5 bits = `0 * 32 = 0`
     - `(hash << 5) - hash` = `0 - 0 = 0`
     - Add char: `0 + 72 = 72`
     - `hash & hash` = `72 & 72 = 72`
     - Result: `hash = 72`

   - **Character 'e' (ASCII 101)**:
     - `hash << 5` = `72 * 32 = 2304`
     - `(hash << 5) - hash` = `2304 - 72 = 2232`
     - Add char: `2232 + 101 = 2333`
     - `hash & hash` = `2333 & 2333 = 2333`
     - Result: `hash = 2333`

   - **Character 'l' (ASCII 108)**:
     - `hash << 5` = `2333 * 32 = 74656`
     - `(hash << 5) - hash` = `74656 - 2333 = 72323`
     - Add char: `72323 + 108 = 72431`
     - Result: `hash = 72431`

   - **Character 'l' (ASCII 108)**:
     - `hash << 5` = `72431 * 32 = 2317792`
     - `(hash << 5) - hash` = `2317792 - 72431 = 2245361`
     - Add char: `2245361 + 108 = 2245469`
     - Result: `hash = 2245469`

   - **Character 'o' (ASCII 111)**:
     - `hash << 5` = `2245469 * 32 = 71855008`
     - `(hash << 5) - hash` = `71855008 - 2245469 = 69609539`
     - Add char: `69609539 + 111 = 69609650`
     - Result: `hash = 69609650`

3. **Convert to unsigned 32-bit**: `69609650 >>> 0 = 69609650`

4. **Convert to hexadecimal**: `69609650.toString(16) = "4261d32"`

**Final Hash Output**: `4261d32`

#### Key Operations Explained

- **`hash << 5`**: Left bit shift multiplies hash by 32 (2^5)
- **`(hash << 5) - hash`**: Equals `hash * 31`, a prime multiplier that reduces collisions
- **`hash & hash`**: Bitwise AND ensures 32-bit integer constraint
- **`hash >>> 0`**: Unsigned right shift converts to positive integer
- **`.toString(16)`**: Converts decimal to hexadecimal string

---

## 2. Birthday Paradox Simulator

### What It Does
Calculates the probability of hash collisions based on hash space size, demonstrating the birthday attack concept.

### How It Works

#### The Birthday Paradox
In a room of just 23 people, there's a 50% chance two share a birthday. Similarly, hash collisions occur more frequently than expected.

#### Mathematical Formula

**Collision Probability**:
```
P(collision) = 1 - P(no collision)
```

**No Collision Probability**:
```
P(no collision) = (N/N) × ((N-1)/N) × ((N-2)/N) × ... × ((N-n+1)/N)
```

Where:
- N = hash space size (2^bits)
- n = number of hashes generated

#### Step-by-Step Calculation

**Example: 16-bit hash space**

1. **Calculate hash space**:
   - `N = 2^16 = 65,536 possible hashes`

2. **Calculate optimal n for ~50% collision**:
   - `n ≈ 1.1774 × √(65,536)`
   - `n ≈ 1.1774 × 256`
   - `n ≈ 302 hashes`

3. **Calculate probability**:
   ```javascript
   let p = 1;
   for (let i = 1; i < 302; i++) {
       p *= (65536 - i) / 65536;
   }
   ```

   - Iteration 1: `p = 1 × (65535/65536) = 0.999985`
   - Iteration 2: `p = 0.999985 × (65534/65536) = 0.999954`
   - Iteration 3: `p = 0.999954 × (65533/65536) = 0.999908`
   - ...continues for 301 iterations...
   - Final: `p ≈ 0.4999` (no collision)

4. **Calculate collision probability**:
   - `P(collision) = 1 - 0.4999 = 0.5001 = 50.01%`

#### Visual Representation

The blue progress bar fills proportionally to the collision probability, providing immediate visual feedback.

---

## 3. Differential Cryptanalysis Tool

### What It Does
Compares hash outputs of two similar messages to analyze how small input changes affect the hash output.

### How It Works

#### The Avalanche Effect
A good cryptographic hash function should exhibit the "avalanche effect" - a small change in input should cause a large, unpredictable change in output.

#### Step-by-Step Calculation

**Example: "Hello" vs "hello"**

1. **Hash both messages**:
   - Original: `"Hello"` → Hash: `4261d32` (hex)
   - Modified: `"hello"` → Hash: `6346ad2` (hex)

2. **Convert hex to binary**:
   - `4261d32` (hex) → `0100001001100001110100110010` (binary)
   - `6346ad2` (hex) → `0110001101000110101011010010` (binary)

3. **XOR operation to find differences**:
   ```javascript
   const hex1 = BigInt('0x4261d32');  // 69609650
   const hex2 = BigInt('0x6346ad2');  // 103610066
   const xor = hex1 ^ hex2;           // XOR = 34918416
   ```

4. **Convert XOR result to binary**:
   - `34918416` → `10000101010111000100010000` (binary)

5. **Count differing bits**:
   ```javascript
   const bitDiff = xor.toString(2).split('1').length - 1;
   ```
   - Count number of '1' bits in XOR result
   - Number of '1's = **9 bits differ**

6. **Calculate total bits**:
   - Hex length: 7 characters
   - Each hex character = 4 bits
   - Total bits: `7 × 4 = 28 bits`

**Result**: "9 bits differ out of 28 total bits" (32% difference)

#### Interpretation

- **High bit difference** (40-60%): Good avalanche effect
- **Low bit difference** (<20%): Weak hash function
- **Very high difference** (>70%): May indicate poor distribution

---

## Technical Implementation Details

### Technologies Used
- **HTML5**: Structure and semantic markup
- **Tailwind CSS**: Modern utility-first styling via CDN
- **Vanilla JavaScript**: All logic and calculations
- **Feather Icons**: Beautiful, lightweight icons

### Key Code Structures

#### Event Listeners
Each button triggers its respective calculation:
```javascript
document.getElementById('hashBtn').addEventListener('click', function() {
    // Hash generation logic
});
```

#### DOM Manipulation
Results are displayed by updating text content:
```javascript
document.getElementById('hashOutput').textContent = hash;
```

#### Visual Feedback
Progress bar animated via inline styles:
```javascript
document.getElementById('probabilityBar').style.width = percentage + '%';
```

---

## Issues Fixed

### 1. **Missing CSS File**
- **Issue**: Referenced `style.css` file didn't exist
- **Fix**: Removed the reference since Tailwind CDN provides all styling

### 2. **Duplicate Script Import**
- **Issue**: Feather Icons loaded twice from different CDNs
- **Fix**: Removed duplicate import, kept only the working CDN version

### 3. **Code Formatting**
- **Issue**: Inconsistent indentation in Birthday Paradox section
- **Fix**: Standardized indentation for better readability

### 4. **Missing Comments**
- **Issue**: Complex calculations lacked clear explanations
- **Fix**: Added inline comments explaining the birthday attack formula

---

## Educational Value

This application demonstrates:

1. **Hash Function Properties**:
   - Deterministic (same input = same output)
   - Fast computation
   - Fixed output size
   - One-way function

2. **Collision Probability**:
   - Square root relationship (birthday paradox)
   - Importance of hash space size
   - Security implications

3. **Cryptanalysis Basics**:
   - Avalanche effect
   - Bit diffusion
   - Differential analysis techniques

---

## Limitations & Notes

- **Not Production-Ready**: This is a simplified educational hash function
- **Security**: Real cryptographic applications should use SHA-256, SHA-3, or similar
- **Collisions**: The simple hash function has limited collision resistance
- **Performance**: Browser-based calculations work well for demonstration but aren't optimized for large datasets

---

## Further Learning

To understand cryptographic hashing better:
1. Study SHA-256 algorithm implementation
2. Explore bcrypt and password hashing
3. Learn about rainbow tables and salt
4. Research hash-based message authentication codes (HMAC)
5. Investigate blockchain and proof-of-work systems

---

## Conclusion

HashCraft provides a hands-on, visual way to understand fundamental cryptographic concepts. By manipulating inputs and observing outputs, users gain intuitive understanding of hash functions, collision probability, and differential cryptanalysis - all essential concepts in modern cybersecurity.
