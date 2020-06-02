# Jest
a JS testing framework
 - well documented - jest.io/docs/em/gettingstarted
 - ensures the integrity of any codebase
 - verbose approach to testing - easier to understand when writing.
Why do we test JS?
 - predictable
 - Loosely typed language and need to adhere to expectations.
 -

Installing JEst
```
npm install jest --save-dev
- add the following to our package.json

{
 "scripts": {
   "test":"jest"
  }
}
npm run test
```

what do Jest tests look like?

test() 
it takes 2 params 
 - test('desc of test', callback defining what test does);
example
```
test('add's 1 +2 to equal 3', () => {
  expect(sum(1,2)).toBe(3);
});
```
Assertions
* toBe() - is the equivalent to a ===
* toEqual() - ==
* toBeNull() - checks to see if its null
* toThrow() - checks for an error
* toBeGreaterThan() - checking to make sure number is greater
* toContain() - checks to see if a given item is inside an array
* toContainEqual() - to check to see if multiple items are in an array
* Can also do negative assertions
not.toBe() = != 
so on.

Describe which can be used to 'group' tests.
```
describe('sum', () => {
 test('add's 1 +2 to equal 3', () => {
   expect(sum(1,2)).toBe(3);
 });
 test('add's 1 +2 to not equal 3', () => {
   expect(sum(1,2)).not.toBe(3);
 });
})
```

