# Calculator Node.js Application
## Complete Project with Debugging & Testing Guide

---

## Project Structure
```
calculator-app/
├── package.json
├── src/
│   ├── calculator.js       (Core calculator logic - HAS BUGS)
│   ├── calculator-advanced.js (Advanced operations - HAS BUGS)
│   ├── history.js          (Operation history)
│   └── index.js            (CLI interface)
├── tests/
│   ├── calculator.test.js
│   ├── calculator-advanced.test.js
│   └── history.test.js
└── README.md
```

---

## STEP 1: Project Setup

### Create project directory
```bash
mkdir calculator-app
cd calculator-app
```

### Initialize npm
```bash
npm init -y
```

### Install dependencies
```bash
# Install Jest for testing
npm install --save-dev jest

# Install readline-sync for CLI input (optional but recommended)
npm install readline-sync

# Install chalk for colored output (optional)
npm install chalk
```

### Update package.json
```json
{
  "name": "calculator-app",
  "version": "1.0.0",
  "description": "Calculator app with debugging and testing demo",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage --verbose",
    "debug": "node --inspect-brk src/index.js"
  },
  "keywords": ["calculator", "debugging", "testing"],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "jest": "^29.7.0"
  },
  "dependencies": {
    "chalk": "^4.1.2",
    "readline-sync": "^1.4.10"
  }
}
```

---

## STEP 2: Create Source Files

### src/calculator.js (Core Calculator - HAS BUGS!)
```javascript
/**
 * Basic Calculator Operations
 * This file contains INTENTIONAL BUGS for debugging demonstration
 */

class Calculator {
    constructor() {
        this.result = 0;
    }

    /**
     * Add two numbers
     * BUG: Doesn't handle string inputs properly
     */
    add(a, b) {
        console.log(`Adding ${a} + ${b}`);
        this.result = a + b;  // BUG: No type conversion
        return this.result;
    }

    /**
     * Subtract two numbers
     * BUG: Parameters are reversed
     */
    subtract(a, b) {
        console.log(`Subtracting ${a} - ${b}`);
        this.result = b - a;  // BUG: Wrong order!
        return this.result;
    }

    /**
     * Multiply two numbers
     * WORKS CORRECTLY
     */
    multiply(a, b) {
        console.log(`Multiplying ${a} * ${b}`);
        a = parseFloat(a);
        b = parseFloat(b);
        this.result = a * b;
        return this.result;
    }

    /**
     * Divide two numbers
     * BUG: No division by zero check
     */
    divide(a, b) {
        console.log(`Dividing ${a} / ${b}`);
        a = parseFloat(a);
        b = parseFloat(b);
        this.result = a / b;  // BUG: Can result in Infinity
        return this.result;
    }

    /**
     * Calculate percentage
     * BUG: Logic error in calculation
     */
    percentage(value, percent) {
        console.log(`Calculating ${percent}% of ${value}`);
        // BUG: Wrong formula - should be (value * percent) / 100
        this.result = value / percent * 100;
        return this.result;
    }

    /**
     * Calculate power
     * WORKS CORRECTLY
     */
    power(base, exponent) {
        console.log(`Calculating ${base} ^ ${exponent}`);
        base = parseFloat(base);
        exponent = parseFloat(exponent);
        this.result = Math.pow(base, exponent);
        return this.result;
    }

    /**
     * Get current result
     */
    getResult() {
        return this.result;
    }

    /**
     * Clear result
     */
    clear() {
        this.result = 0;
        console.log('Calculator cleared');
    }
}

module.exports = Calculator;
```

---

### src/calculator-advanced.js (Advanced Operations - HAS BUGS!)
```javascript
/**
 * Advanced Calculator Operations
 * Contains INTENTIONAL BUGS for debugging
 */

/**
 * Calculate square root
 * BUG: No validation for negative numbers
 */
function squareRoot(number) {
    console.log(`Calculating square root of ${number}`);
    // BUG: No check for negative numbers
    return Math.sqrt(number);
}

/**
 * Calculate factorial
 * BUG: Doesn't handle 0 correctly, no validation
 */
function factorial(n) {
    console.log(`Calculating factorial of ${n}`);
    
    // BUG: Should return 1 for n = 0
    if (n <= 1) return n;
    
    // BUG: No validation for negative numbers or non-integers
    return n * factorial(n - 1);
}

/**
 * Check if number is prime
 * BUG: Incorrect logic
 */
function isPrime(num) {
    console.log(`Checking if ${num} is prime`);
    
    // BUG: 1 is not prime, but this returns true
    if (num <= 1) return true;
    
    // BUG: Should check up to sqrt(num), not num/2
    for (let i = 2; i < num / 2; i++) {
        if (num % i === 0) return false;
    }
    return true;
}

/**
 * Calculate average of array
 * BUG: Doesn't validate input
 */
function average(numbers) {
    console.log(`Calculating average of ${numbers}`);
    
    // BUG: No check for empty array
    const sum = numbers.reduce((acc, num) => acc + num, 0);
    return sum / numbers.length;  // Will return NaN for empty array
}

/**
 * Find maximum number
 * WORKS CORRECTLY
 */
function findMax(numbers) {
    console.log(`Finding max of ${numbers}`);
    
    if (!Array.isArray(numbers) || numbers.length === 0) {
        throw new Error('Invalid input: expected non-empty array');
    }
    
    return Math.max(...numbers);
}

/**
 * Find minimum number
 * BUG: Wrong implementation
 */
function findMin(numbers) {
    console.log(`Finding min of ${numbers}`);
    
    // BUG: Returns max instead of min!
    return Math.max(...numbers);
}

/**
 * Round to decimal places
 * BUG: Precision issues
 */
function roundToDecimal(number, decimals) {
    console.log(`Rounding ${number} to ${decimals} decimals`);
    
    // BUG: This can have floating point precision issues
    return Math.round(number * Math.pow(10, decimals)) / Math.pow(10, decimals);
}

module.exports = {
    squareRoot,
    factorial,
    isPrime,
    average,
    findMax,
    findMin,
    roundToDecimal
};
```

---

### src/history.js (Operation History)
```javascript
/**
 * Calculator History Management
 * Stores operation history
 */

class CalculatorHistory {
    constructor() {
        this.history = [];
        this.maxHistorySize = 10;
    }

    /**
     * Add operation to history
     */
    addOperation(operation, operands, result) {
        const entry = {
            timestamp: new Date(),
            operation,
            operands,
            result
        };

        this.history.push(entry);

        // Keep only last maxHistorySize entries
        if (this.history.length > this.maxHistorySize) {
            this.history.shift();
        }

        return entry;
    }

    /**
     * Get all history
     */
    getHistory() {
        return [...this.history];
    }

    /**
     * Get last operation
     */
    getLastOperation() {
        return this.history[this.history.length - 1];
    }

    /**
     * Clear history
     */
    clearHistory() {
        this.history = [];
    }

    /**
     * Get history size
     */
    size() {
        return this.history.length;
    }

    /**
     * Display formatted history
     */
    displayHistory() {
        if (this.history.length === 0) {
            console.log('No history available');
            return;
        }

        console.log('\n=== Calculation History ===');
        this.history.forEach((entry, index) => {
            const time = entry.timestamp.toLocaleTimeString();
            console.log(`${index + 1}. [${time}] ${entry.operation}(${entry.operands.join(', ')}) = ${entry.result}`);
        });
        console.log('===========================\n');
    }
}

module.exports = CalculatorHistory;
```

---

### src/index.js (CLI Interface)
```javascript
/**
 * Calculator CLI Interface
 * Interactive calculator with menu
 */

const readline = require('readline-sync');
const Calculator = require('./calculator');
const CalculatorHistory = require('./history');
const {
    squareRoot,
    factorial,
    isPrime,
    average,
    findMax,
    findMin,
    roundToDecimal
} = require('./calculator-advanced');

// Try to use chalk for colors, fallback if not available
let chalk;
try {
    chalk = require('chalk');
} catch (e) {
    // Fallback: no colors
    chalk = {
        green: (text) => text,
        red: (text) => text,
        yellow: (text) => text,
        blue: (text) => text,
        cyan: (text) => text
    };
}

const calc = new Calculator();
const history = new CalculatorHistory();

function displayMenu() {
    console.log('\n' + chalk.cyan('='.repeat(40)));
    console.log(chalk.cyan('         CALCULATOR APPLICATION'));
    console.log(chalk.cyan('='.repeat(40)));
    console.log(chalk.yellow('\nBasic Operations:'));
    console.log('1.  Add');
    console.log('2.  Subtract');
    console.log('3.  Multiply');
    console.log('4.  Divide');
    console.log('5.  Percentage');
    console.log('6.  Power');
    console.log(chalk.yellow('\nAdvanced Operations:'));
    console.log('7.  Square Root');
    console.log('8.  Factorial');
    console.log('9.  Check Prime');
    console.log('10. Average of Numbers');
    console.log('11. Find Max');
    console.log('12. Find Min');
    console.log(chalk.yellow('\nUtility:'));
    console.log('13. View History');
    console.log('14. Clear Calculator');
    console.log('15. Exit');
    console.log(chalk.cyan('='.repeat(40)));
}

function getNumberInput(prompt) {
    const input = readline.question(chalk.green(prompt));
    return input;
}

function getArrayInput(prompt) {
    const input = readline.question(chalk.green(prompt));
    return input.split(',').map(n => parseFloat(n.trim()));
}

function performOperation() {
    displayMenu();
    const choice = readline.question(chalk.blue('\nEnter your choice (1-15): '));

    try {
        let result;
        let a, b, numbers;

        switch (choice) {
            case '1':
                a = getNumberInput('Enter first number: ');
                b = getNumberInput('Enter second number: ');
                result = calc.add(a, b);
                history.addOperation('add', [a, b], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '2':
                a = getNumberInput('Enter first number: ');
                b = getNumberInput('Enter second number: ');
                result = calc.subtract(a, b);
                history.addOperation('subtract', [a, b], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '3':
                a = getNumberInput('Enter first number: ');
                b = getNumberInput('Enter second number: ');
                result = calc.multiply(a, b);
                history.addOperation('multiply', [a, b], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '4':
                a = getNumberInput('Enter dividend: ');
                b = getNumberInput('Enter divisor: ');
                result = calc.divide(a, b);
                history.addOperation('divide', [a, b], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '5':
                a = getNumberInput('Enter value: ');
                b = getNumberInput('Enter percentage: ');
                result = calc.percentage(a, b);
                history.addOperation('percentage', [a, b], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '6':
                a = getNumberInput('Enter base: ');
                b = getNumberInput('Enter exponent: ');
                result = calc.power(a, b);
                history.addOperation('power', [a, b], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '7':
                a = getNumberInput('Enter number: ');
                result = squareRoot(parseFloat(a));
                history.addOperation('squareRoot', [a], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '8':
                a = getNumberInput('Enter number: ');
                result = factorial(parseInt(a));
                history.addOperation('factorial', [a], result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '9':
                a = getNumberInput('Enter number: ');
                result = isPrime(parseInt(a));
                history.addOperation('isPrime', [a], result);
                console.log(chalk.green(`\n${a} is ${result ? '' : 'not '}prime`));
                break;

            case '10':
                numbers = getArrayInput('Enter numbers separated by comma: ');
                result = average(numbers);
                history.addOperation('average', numbers, result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '11':
                numbers = getArrayInput('Enter numbers separated by comma: ');
                result = findMax(numbers);
                history.addOperation('findMax', numbers, result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '12':
                numbers = getArrayInput('Enter numbers separated by comma: ');
                result = findMin(numbers);
                history.addOperation('findMin', numbers, result);
                console.log(chalk.green(`\nResult: ${result}`));
                break;

            case '13':
                history.displayHistory();
                break;

            case '14':
                calc.clear();
                history.clearHistory();
                console.log(chalk.yellow('\nCalculator and history cleared!'));
                break;

            case '15':
                console.log(chalk.cyan('\nThank you for using Calculator!'));
                process.exit(0);

            default:
                console.log(chalk.red('\nInvalid choice! Please try again.'));
        }

    } catch (error) {
        console.log(chalk.red(`\nError: ${error.message}`));
    }

    // Ask if user wants to continue
    const continueCalc = readline.question(chalk.blue('\nPerform another operation? (y/n): '));
    if (continueCalc.toLowerCase() === 'y') {
        performOperation();
    } else {
        console.log(chalk.cyan('\nThank you for using Calculator!'));
        process.exit(0);
    }
}

// Start the application
console.log(chalk.green('\nWelcome to Calculator Application!'));
performOperation();
```

---

## STEP 3: Create Test Files

### tests/calculator.test.js
```javascript
const Calculator = require('../src/calculator');

describe('Calculator Basic Operations', () => {
    let calc;

    beforeEach(() => {
        calc = new Calculator();
    });

    describe('Addition', () => {
        test('should add two positive numbers correctly', () => {
            expect(calc.add(5, 3)).toBe(8);
        });

        test('should add negative numbers correctly', () => {
            expect(calc.add(-5, -3)).toBe(-8);
        });

        test('should handle string inputs (type coercion)', () => {
            // This test will FAIL due to bug
            expect(calc.add('5', '3')).toBe(8);
        });

        test('should add decimal numbers correctly', () => {
            expect(calc.add(0.1, 0.2)).toBeCloseTo(0.3);
        });
    });

    describe('Subtraction', () => {
        test('should subtract two numbers correctly', () => {
            // This test will FAIL due to bug (reversed parameters)
            expect(calc.subtract(10, 3)).toBe(7);
        });

        test('should handle negative results', () => {
            // This test will FAIL due to bug
            expect(calc.subtract(3, 10)).toBe(-7);
        });

        test('should subtract zero', () => {
            // This test will FAIL due to bug
            expect(calc.subtract(5, 0)).toBe(5);
        });
    });

    describe('Multiplication', () => {
        test('should multiply two positive numbers', () => {
            expect(calc.multiply(5, 3)).toBe(15);
        });

        test('should handle zero multiplication', () => {
            expect(calc.multiply(5, 0)).toBe(0);
        });

        test('should handle negative multiplication', () => {
            expect(calc.multiply(-5, 3)).toBe(-15);
        });

        test('should handle string inputs', () => {
            expect(calc.multiply('4', '5')).toBe(20);
        });
    });

    describe('Division', () => {
        test('should divide two numbers correctly', () => {
            expect(calc.divide(10, 2)).toBe(5);
        });

        test('should handle decimal division', () => {
            expect(calc.divide(7, 2)).toBe(3.5);
        });

        test('should handle division by zero', () => {
            // This test will FAIL - no proper error handling
            expect(() => calc.divide(10, 0)).toThrow();
        });

        test('should not return Infinity', () => {
            // This test will FAIL due to bug
            const result = calc.divide(10, 0);
            expect(isFinite(result)).toBe(true);
        });
    });

    describe('Percentage', () => {
        test('should calculate percentage correctly', () => {
            // This test will FAIL due to wrong formula
            expect(calc.percentage(200, 10)).toBe(20);
        });

        test('should calculate 50% correctly', () => {
            // This test will FAIL due to bug
            expect(calc.percentage(100, 50)).toBe(50);
        });

        test('should handle 100%', () => {
            // This test will FAIL due to bug
            expect(calc.percentage(80, 100)).toBe(80);
        });
    });

    describe('Power', () => {
        test('should calculate power correctly', () => {
            expect(calc.power(2, 3)).toBe(8);
        });

        test('should handle power of zero', () => {
            expect(calc.power(5, 0)).toBe(1);
        });

        test('should handle negative exponents', () => {
            expect(calc.power(2, -2)).toBe(0.25);
        });
    });

    describe('Utility Methods', () => {
        test('should get current result', () => {
            calc.add(5, 3);
            expect(calc.getResult()).toBe(8);
        });

        test('should clear result', () => {
            calc.add(5, 3);
            calc.clear();
            expect(calc.getResult()).toBe(0);
        });
    });
});
```

---

### tests/calculator-advanced.test.js
```javascript
const {
    squareRoot,
    factorial,
    isPrime,
    average,
    findMax,
    findMin,
    roundToDecimal
} = require('../src/calculator-advanced');

describe('Advanced Calculator Operations', () => {

    describe('Square Root', () => {
        test('should calculate square root correctly', () => {
            expect(squareRoot(16)).toBe(4);
            expect(squareRoot(25)).toBe(5);
        });

        test('should handle decimal numbers', () => {
            expect(squareRoot(2)).toBeCloseTo(1.414, 2);
        });

        test('should handle negative numbers', () => {
            // This test will FAIL - no validation
            expect(() => squareRoot(-4)).toThrow();
        });

        test('should not return NaN for negative numbers', () => {
            // This test will FAIL due to bug
            expect(isNaN(squareRoot(-4))).toBe(false);
        });
    });

    describe('Factorial', () => {
        test('should calculate factorial correctly', () => {
            expect(factorial(5)).toBe(120);
            expect(factorial(3)).toBe(6);
        });

        test('should handle factorial of 0', () => {
            // This test will FAIL - wrong logic for 0
            expect(factorial(0)).toBe(1);
        });

        test('should handle factorial of 1', () => {
            expect(factorial(1)).toBe(1);
        });

        test('should reject negative numbers', () => {
            // This test will FAIL - no validation
            expect(() => factorial(-5)).toThrow();
        });
    });

    describe('Prime Number Check', () => {
        test('should identify prime numbers correctly', () => {
            expect(isPrime(2)).toBe(true);
            expect(isPrime(3)).toBe(true);
            expect(isPrime(5)).toBe(true);
            expect(isPrime(7)).toBe(true);
        });

        test('should identify non-prime numbers', () => {
            expect(isPrime(4)).toBe(false);
            expect(isPrime(6)).toBe(false);
            expect(isPrime(9)).toBe(false);
        });

        test('should handle 1 correctly', () => {
            // This test will FAIL - 1 is not prime
            expect(isPrime(1)).toBe(false);
        });

        test('should handle 0 and negative numbers', () => {
            // This test will FAIL due to bug
            expect(isPrime(0)).toBe(false);
            expect(isPrime(-5)).toBe(false);
        });
    });

    describe('Average', () => {
        test('should calculate average correctly', () => {
            expect(average([1, 2, 3, 4, 5])).toBe(3);
            expect(average([10, 20, 30])).toBe(20);
        });

        test('should handle single number', () => {
            expect(average([5])).toBe(5);
        });

        test('should handle empty array', () => {
            // This test will FAIL - no validation
            expect(() => average([])).toThrow();
        });

        test('should not return NaN for empty array', () => {
            // This test will FAIL due to bug
            expect(isNaN(average([]))).toBe(false);
        });
    });

    describe('Find Max', () => {
        test('should find maximum number', () => {
            expect(findMax([1, 5, 3, 9, 2])).toBe(9);
            expect(findMax([10, 20, 5])).toBe(20);
        });

        test('should handle negative numbers', () => {
            expect(findMax([-5, -1, -10])).toBe(-1);
        });

        test('should throw error for empty array', () => {
            expect(() => findMax([])).toThrow();
        });
    });

    describe('Find Min', () => {
        test('should find minimum number', () => {
            // This test will FAIL - returns max instead!
            expect(findMin([1, 5, 3, 9, 2])).toBe(1);
        });

        test('should handle negative numbers', () => {
            // This test will FAIL due to bug
            expect(findMin([-5, -1, -10])).toBe(-10);
        });

        test('should handle single number', () => {
            // This test will FAIL due to bug
            expect(findMin([5])).toBe(5);
        });
    });

    describe('Round to Decimal', () => {
        test('should round to specified decimals', () => {
            expect(roundToDecimal(3.14159, 2)).toBe(3.14);
            expect(roundToDecimal(2.7182, 3)).toBe(2.718);
        });

        test('should handle whole numbers', () => {
            expect(roundToDecimal(5, 2)).toBe(5);
        });

        test('should handle zero decimals', () => {
            expect(roundToDecimal(3.7, 0)).toBe(4);
        });
    });
});
```

---

### tests/history.test.js
```javascript
const CalculatorHistory = require('../src/history');

describe('Calculator History', () => {
    let history;

    beforeEach(() => {
        history = new CalculatorHistory();
    });

    describe('Adding Operations', () => {
        test('should add operation to history', () => {
            history.addOperation('add', [5, 3], 8);
            expect(history.size()).toBe(1);
        });

        test('should store operation details correctly', () => {
            history.addOperation('multiply', [4, 5], 20);
            const last = history.getLastOperation();
            
            expect(last.operation).toBe('multiply');
            expect(last.operands).toEqual([4, 5]);
            expect(last.result).toBe(20);
        });

        test('should include timestamp', () => {
            history.addOperation('add', [1, 2], 3);
            const last = history.getLastOperation();
            
            expect(last.timestamp).toBeInstanceOf(Date);
        });
    });

    describe('History Limits', () => {
        test('should respect max history size', () => {
            // Add 15 operations (max is 10)
            for (let i = 0; i < 15; i++) {
                history.addOperation('add', [i, i], i * 2);
            }
            
            expect(history.size()).toBe(10);
        });

        test('should keep most recent operations', () => {
            for (let i = 0; i < 15; i++) {
                history.addOperation('add', [i, i], i * 2);
            }
            
            const allHistory = history.getHistory();
            expect(allHistory[0].result).toBe(10); // Should start from 10, not 0
        });
    });

    describe('Retrieving History', () => {
        test('should get all history', () => {
            history.addOperation('add', [1, 2], 3);
            history.addOperation('subtract', [5, 3], 2);
            
            const allHistory = history.getHistory();
            expect(allHistory).toHaveLength(2);
        });

        test('should get last operation', () => {
            history.addOperation('add', [1, 2], 3);
            history.addOperation('multiply', [4, 5], 20);
            
            const last = history.getLastOperation();
            expect(last.operation).toBe('multiply');
        });

        test('should return copy of history array', () => {
            history.addOperation('add', [1, 2], 3);
            const historyArray = history.getHistory();
            historyArray.push({ fake: 'data' });
            
            expect(history.size()).toBe(1); // Original unchanged
        });
    });

    describe('Clearing History', () => {
        test('should clear all history', () => {
            history.addOperation('add', [1, 2], 3);
            history.addOperation('multiply', [4, 5], 20);
            history.clearHistory();
            
            expect(history.size()).toBe(0);
        });

        test('should return empty array after clear', () => {
            history.addOperation('add', [1, 2], 3);
            history.clearHistory();
            
            expect(history.getHistory()).toEqual([]);
        });
    });
});
```

---

## STEP 4: Running and Testing the Application

### 4.1 Install Dependencies
```bash
npm install
```

### 4.2 Run the Calculator
```bash
npm start
```

### 4.3 Run Tests (You'll see failures!)
```bash
npm test
```

### 4.4 Run Tests with Coverage
```bash
npm run test:coverage
```

### 4.5 Run Tests in Watch Mode
```bash
npm run test:watch
```

---

## STEP 5: DEBUGGING GUIDE

### Debugging Method 1: Using console.log

#### Bug in Addition Function (calculator.js)
```javascript
// Add debugging statements
add(a, b) {
    console.log('DEBUG: Type of a:', typeof a, 'Value:', a);
    console.log('DEBUG: Type of b:', typeof b, 'Value:', b);
    this.result = a + b;
    console.log('DEBUG: Result:', this.result, 'Type:', typeof this.result);
    return this.result;
}
```

**Test it:**
```bash
# Run the app and try: 5 + 3
# Then try: "5" + "3" (in test it will be strings)
npm start
```

**What you'll see:**
- When strings: `"5" + "3" = "53"` (string concatenation!)
- **Fix:** Add `parseFloat()` conversion

---

### Debugging Method 2: Using debugger Statement

#### Bug in Subtraction Function
```javascript
subtract(a, b) {
    debugger;  // Execution will pause here
    console.log(`Subtracting ${a} - ${b}`);
    this.result = b - a;  // Check this line carefully!
    return this.result;
}
```

**How to use:**
```bash
# Run with Chrome DevTools
node --inspect-brk src/index.js

# Then open: chrome://inspect in Chrome
# Click "inspect" and use debugging tools
```

**What you'll discover:**
- Parameters are reversed: `b - a` instead of `a - b`
- **Fix:** Change to `this.result = a - b;`

---

### Debugging Method 3: Using VS Code Debugger

#### Setup launch.json
Create `.vscode/launch.json`:
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Debug Calculator",
            "program": "${workspaceFolder}/src/index.js",
            "console": "integratedTerminal"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Debug Tests",
            "program": "${workspaceFolder}/node_modules/.bin/jest",
            "args": ["--runInBand"],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen"
        }
    ]
}
```

**Steps:**
1. Set breakpoints by clicking left of line numbers
2. Press F5 or click "Run and Debug"
3. Step through code with F10 (step over) or F11 (step into)

---

### Debugging Method 4: Using Jest's --watch Mode

```bash
npm run test:watch
```

**Workflow:**
1. Tests run automatically on file changes
2. Focus on one test file: Press `p` and type filename
3. Focus on one test: Press `t` and type test name
4. See immediate feedback as you fix bugs

---

## STEP 6: BUGS TO FIND AND FIX

### Bug #1: Addition with Strings (calculator.js)
**Location:** `add(a, b)` method

**Problem:**
```javascript
this.result = a + b;  // "5" + "3" = "53"
```

**Fix:**
```javascript
add(a, b) {
    a = parseFloat(a);
    b = parseFloat(b);
    this.result = a + b;
    return this.result;
}
```

**Test to verify:**
```bash
npm test -- calculator.test.js -t "should handle string inputs"
```

---

### Bug #2: Reversed Subtraction (calculator.js)
**Location:** `subtract(a, b)` method

**Problem:**
```javascript
this.result = b - a;  // Wrong order!
```

**Fix:**
```javascript
subtract(a, b) {
    a = parseFloat(a);
    b = parseFloat(b);
    this.result = a - b;  // Correct order
    return this.result;
}
```

**Test to verify:**
```bash
npm test -- calculator.test.js -t "Subtraction"
```

---

### Bug #3: Division by Zero (calculator.js)
**Location:** `divide(a, b)` method

**Problem:**
```javascript
this.result = a / b;  // Returns Infinity when b = 0
```

**Fix:**
```javascript
divide(a, b) {
    a = parseFloat(a);
    b = parseFloat(b);
    
    if (b === 0) {
        throw new Error('Cannot divide by zero');
    }
    
    this.result = a / b;
    return this.result;
}
```

**Test to verify:**
```bash
npm test -- calculator.test.js -t "should handle division by zero"
```

---

### Bug #4: Wrong Percentage Formula (calculator.js)
**Location:** `percentage(value, percent)` method

**Problem:**
```javascript
this.result = value / percent * 100;  // Wrong formula!
```

**Fix:**
```javascript
percentage(value, percent) {
    value = parseFloat(value);
    percent = parseFloat(percent);
    this.result = (value * percent) / 100;  // Correct formula
    return this.result;
}
```

**Test to verify:**
```bash
npm test -- calculator.test.js -t "Percentage"
```

---

### Bug #5: Square Root of Negative Numbers (calculator-advanced.js)
**Location:** `squareRoot(number)` function

**Problem:**
```javascript
return Math.sqrt(number);  // Returns NaN for negative numbers
```

**Fix:**
```javascript
function squareRoot(number) {
    number = parseFloat(number);
    
    if (number < 0) {
        throw new Error('Cannot calculate square root of negative number');
    }
    
    return Math.sqrt(number);
}
```

**Test to verify:**
```bash
npm test -- calculator-advanced.test.js -t "should handle negative numbers"
```

---

### Bug #6: Factorial of Zero (calculator-advanced.js)
**Location:** `factorial(n)` function

**Problem:**
```javascript
if (n <= 1) return n;  // Returns 0 for factorial(0), should return 1
```

**Fix:**
```javascript
function factorial(n) {
    n = parseInt(n);
    
    if (n < 0) {
        throw new Error('Cannot calculate factorial of negative number');
    }
    
    if (n === 0 || n === 1) {
        return 1;  // 0! = 1 and 1! = 1
    }
    
    return n * factorial(n - 1);
}
```

**Test to verify:**
```bash
npm test -- calculator-advanced.test.js -t "should handle factorial of 0"
```

---

### Bug #7: Prime Number Check for 1 (calculator-advanced.js)
**Location:** `isPrime(num)` function

**Problem:**
```javascript
if (num <= 1) return true;  // 1 is NOT prime!
```

**Fix:**
```javascript
function isPrime(num) {
    num = parseInt(num);
    
    if (num <= 1) return false;  // 0, 1, and negatives are not prime
    if (num === 2) return true;   // 2 is prime
    if (num % 2 === 0) return false;  // Even numbers aren't prime
    
    // Check odd divisors up to square root
    for (let i = 3; i <= Math.sqrt(num); i += 2) {
        if (num % i === 0) return false;
    }
    return true;
}
```

**Test to verify:**
```bash
npm test -- calculator-advanced.test.js -t "Prime Number Check"
```

---

### Bug #8: Average of Empty Array (calculator-advanced.js)
**Location:** `average(numbers)` function

**Problem:**
```javascript
const sum = numbers.reduce((acc, num) => acc + num, 0);
return sum / numbers.length;  // Returns NaN for empty array
```

**Fix:**
```javascript
function average(numbers) {
    if (!Array.isArray(numbers) || numbers.length === 0) {
        throw new Error('Cannot calculate average of empty array');
    }
    
    const sum = numbers.reduce((acc, num) => acc + num, 0);
    return sum / numbers.length;
}
```

**Test to verify:**
```bash
npm test -- calculator-advanced.test.js -t "should handle empty array"
```

---

### Bug #9: Find Min Returns Max (calculator-advanced.js)
**Location:** `findMin(numbers)` function

**Problem:**
```javascript
return Math.max(...numbers);  // Returns max instead of min!
```

**Fix:**
```javascript
function findMin(numbers) {
    if (!Array.isArray(numbers) || numbers.length === 0) {
        throw new Error('Invalid input: expected non-empty array');
    }
    
    return Math.min(...numbers);  // Correct function
}
```

**Test to verify:**
```bash
npm test -- calculator-advanced.test.js -t "Find Min"
```

---

## STEP 7: COMPLETE DEBUGGING WORKFLOW

### Phase 1: Run Tests and Identify Failures
```bash
npm test
```

**Expected Output:**
```
FAIL tests/calculator.test.js
  ● Calculator Basic Operations › Addition › should handle string inputs
  ● Calculator Basic Operations › Subtraction › should subtract two numbers correctly
  ● Calculator Basic Operations › Division › should handle division by zero
  ● Calculator Basic Operations › Percentage › should calculate percentage correctly
  
FAIL tests/calculator-advanced.test.js
  ● Advanced Calculator Operations › Square Root › should handle negative numbers
  ● Advanced Calculator Operations › Factorial › should handle factorial of 0
  ● Advanced Calculator Operations › Prime Number Check › should handle 1 correctly
  ● Advanced Calculator Operations › Average › should handle empty array
  ● Advanced Calculator Operations › Find Min › should find minimum number

PASS tests/history.test.js
```

---

### Phase 2: Debug Each Bug Systematically

#### Example: Debugging the Addition Bug

**Step 1: Write a simple test case**
```javascript
// Create a test file: debug-test.js
const Calculator = require('./src/calculator');
const calc = new Calculator();

console.log('Testing addition with numbers:');
console.log('5 + 3 =', calc.add(5, 3));

console.log('\nTesting addition with strings:');
console.log('"5" + "3" =', calc.add('5', '3'));
console.log('Type of result:', typeof calc.getResult());
```

**Step 2: Run the debug test**
```bash
node debug-test.js
```

**Step 3: Analyze output**
```
Testing addition with numbers:
Adding 5 + 3
5 + 3 = 8

Testing addition with strings:
Adding 5 + 3
"5" + "3" = 53
Type of result: string
```

**Step 4: Add more debugging**
```javascript
add(a, b) {
    console.log('=== DEBUG ADD ===');
    console.log('Input a:', a, '| Type:', typeof a);
    console.log('Input b:', b, '| Type:', typeof b);
    
    this.result = a + b;
    
    console.log('Result:', this.result, '| Type:', typeof this.result);
    console.log('Expected: number, Got:', typeof this.result);
    console.log('=================\n');
    
    return this.result;
}
```

**Step 5: Implement fix**
```javascript
add(a, b) {
    a = parseFloat(a);
    b = parseFloat(b);
    this.result = a + b;
    return this.result;
}
```

**Step 6: Verify fix**
```bash
npm test -- -t "Addition"
```

---

### Phase 3: Using Chrome DevTools

**Step 1: Start debugger**
```bash
node --inspect-brk src/index.js
```

**Step 2: Open Chrome**
- Navigate to `chrome://inspect`
- Click "inspect" under Remote Target

**Step 3: Set breakpoints**
- Open `calculator.js` in Sources tab
- Click line number to set breakpoint
- E.g., line with `this.result = b - a;` in subtract method

**Step 4: Interact with app**
- Choose subtraction (option 2)
- Enter: 10 and 3
- Execution pauses at breakpoint

**Step 5: Inspect variables**
- Hover over `a` → See value: 10
- Hover over `b` → See value: 3
- Hover over expression `b - a` → See: -7 (Wrong!)
- Hover over expression `a - b` → See: 7 (Correct!)

**Step 6: Fix the bug**
```javascript
this.result = a - b;  // Fixed!
```

---

## STEP 8: TESTING BEST PRACTICES

### Writing Good Tests

#### 1. Test Structure: AAA Pattern
```javascript
test('should calculate percentage correctly', () => {
    // Arrange: Set up test data
    const calc = new Calculator();
    const value = 200;
    const percent = 10;
    
    // Act: Execute the function
    const result = calc.percentage(value, percent);
    
    // Assert: Check the result
    expect(result).toBe(20);
});
```

#### 2. Descriptive Test Names
```javascript
// Bad
test('test1', () => { ... });

// Good
test('should return 20 when calculating 10% of 200', () => { ... });
```

#### 3. Test Edge Cases
```javascript
describe('Division', () => {
    test('normal case: 10 / 2', () => { ... });
    test('edge case: division by zero', () => { ... });
    test('edge case: division resulting in decimal', () => { ... });
    test('edge case: negative numbers', () => { ... });
});
```

#### 4. Use beforeEach for Setup
```javascript
describe('Calculator', () => {
    let calc;
    
    beforeEach(() => {
        calc = new Calculator();  // Fresh instance for each test
    });
    
    test('test 1', () => { ... });
    test('test 2', () => { ... });
});
```

---

### Test Coverage Analysis

**Run coverage report:**
```bash
npm run test:coverage
```

**Understanding coverage:**
```
--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   85.71 |    66.67 |   90.91 |   85.71 |
 calculator.js      |   88.89 |    70.00 |   100.0 |   88.89 |
 calculator-adv.js  |   82.35 |    60.00 |   85.71 |   82.35 |
 history.js         |   100.0 |   100.0 |   100.0 |   100.0 |
--------------------|---------|----------|---------|---------|
```

**Coverage Metrics:**
- **Statements**: Lines of code executed
- **Branches**: if/else paths taken
- **Functions**: Functions called
- **Lines**: Physical lines covered

**Goal: Aim for 80%+ coverage**

---

## STEP 9: FIXING ALL BUGS - COMPLETE SOLUTION

### Fixed calculator.js
```javascript
class Calculator {
    constructor() {
        this.result = 0;
    }

    add(a, b) {
        a = parseFloat(a);
        b = parseFloat(b);
        this.result = a + b;
        return this.result;
    }

    subtract(a, b) {
        a = parseFloat(a);
        b = parseFloat(b);
        this.result = a - b;  // FIXED: correct order
        return this.result;
    }

    multiply(a, b) {
        a = parseFloat(a);
        b = parseFloat(b);
        this.result = a * b;
        return this.result;
    }

    divide(a, b) {
        a = parseFloat(a);
        b = parseFloat(b);
        
        if (b === 0) {  // FIXED: added validation
            throw new Error('Cannot divide by zero');
        }
        
        this.result = a / b;
        return this.result;
    }

    percentage(value, percent) {
        value = parseFloat(value);
        percent = parseFloat(percent);
        this.result = (value * percent) / 100;  // FIXED: correct formula
        return this.result;
    }

    power(base, exponent) {
        base = parseFloat(base);
        exponent = parseFloat(exponent);
        this.result = Math.pow(base, exponent);
        return this.result;
    }

    getResult() {
        return this.result;
    }

    clear() {
        this.result = 0;
    }
}

module.exports = Calculator;
```

---

### Fixed calculator-advanced.js
```javascript
function squareRoot(number) {
    number = parseFloat(number);
    
    if (number < 0) {  // FIXED: added validation
        throw new Error('Cannot calculate square root of negative number');
    }
    
    return Math.sqrt(number);
}

function factorial(n) {
    n = parseInt(n);
    
    if (n < 0) {  // FIXED: added validation
        throw new Error('Cannot calculate factorial of negative number');
    }
    
    if (n === 0 || n === 1) {  // FIXED: correct logic for 0
        return 1;
    }
    
    return n * factorial(n - 1);
}

function isPrime(num) {
    num = parseInt(num);
    
    if (num <= 1) return false;  // FIXED: 1 is not prime
    if (num === 2) return true;
    if (num % 2 === 0) return false;
    
    // FIXED: check up to sqrt(num)
    for (let i = 3; i <= Math.sqrt(num); i += 2) {
        if (num % i === 0) return false;
    }
    return true;
}

function average(numbers) {
    if (!Array.isArray(numbers) || numbers.length === 0) {  // FIXED: validation
        throw new Error('Cannot calculate average of empty array');
    }
    
    const sum = numbers.reduce((acc, num) => acc + num, 0);
    return sum / numbers.length;
}

function findMax(numbers) {
    if (!Array.isArray(numbers) || numbers.length === 0) {
        throw new Error('Invalid input: expected non-empty array');
    }
    
    return Math.max(...numbers);
}

function findMin(numbers) {
    if (!Array.isArray(numbers) || numbers.length === 0) {
        throw new Error('Invalid input: expected non-empty array');
    }
    
    return Math.min(...numbers);  // FIXED: was Math.max
}

function roundToDecimal(number, decimals) {
    return Math.round(number * Math.pow(10, decimals)) / Math.pow(10, decimals);
}

module.exports = {
    squareRoot,
    factorial,
    isPrime,
    average,
    findMax,
    findMin,
    roundToDecimal
};
```

---

## STEP 10: VERIFICATION

### Run all tests - should pass now!
```bash
npm test
```

**Expected Output:**
```
PASS tests/calculator.test.js
PASS tests/calculator-advanced.test.js
PASS tests/history.test.js

Test Suites: 3 passed, 3 total
Tests:       42 passed, 42 total
Snapshots:   0 total
Time:        2.345 s
```

### Check coverage
```bash
npm run test:coverage
```

**Expected Output:**
```
--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   98.41 |    95.45 |   100.0 |   98.41 |
 calculator.js      |   100.0 |   100.0 |   100.0 |   100.0 |
 calculator-adv.js  |   97.06 |    91.67 |   100.0 |   97.06 |
 history.js         |   100.0 |   100.0 |   100.0 |   100.0 |
--------------------|---------|----------|---------|---------|
```

---

## STUDENT EXERCISES

### Exercise 1: Find and Fix Remaining Bugs
Students should find any bugs in `roundToDecimal()` function

### Exercise 2: Add New Operations
Add these with tests:
1. Modulo operation (`a % b`)
2. Absolute value
3. GCD (Greatest Common Divisor)

### Exercise 3: Improve Error Messages
Make error messages more user-friendly

### Exercise 4: Add Input Validation
Validate all user inputs in the CLI

### Exercise 5: Create Test Suite
Write comprehensive tests for new features

---

## ADDITIONAL RESOURCES

### Debugging Resources
- Chrome DevTools: https://developer.chrome.com/docs/devtools/
- Node.js Debugging: https://nodejs.org/en/docs/guides/debugging-getting-started/
- VS Code Debugging: https://code.visualstudio.com/docs/editor/debugging

### Testing Resources
- Jest Documentation: https://jestjs.io/
- Testing Best Practices: https://testingjavascript.com/
- TDD Guide: https://martinfowler.com/bliki/TestDrivenDevelopment.html

### Practice Platforms
- Exercism: https://exercism.org/tracks/javascript
- LeetCode: https://leetcode.com/
- HackerRank: https://www.hackerrank.com/domains/tutorials/10-days-of-javascript

---

**Key Takeaways:**
1. Tests catch bugs before production
2. Multiple debugging tools for different scenarios
3. Good test coverage ensures code quality
4. Error handling is crucial
5. Type conversion matters in JavaScript
