# AOC23, A Geometric Solution to Day 21

Code for my solution is here https://github.com/villuna/aoc23/blob/main/rust/src/day21.rs sorry about the mess. I figured out this whole geometric intuition myself, but I credit my friends from the uq computing society discord for figuring out that there was something fishy about the input data.

I figured this out after banging my head against the wall trying to implement some kind of memoised brute force search solution,
but realised this after looking at our input. This solution only requires basic geometric intuition, there'll be no crazy maths
here.

## The first observation - Parity

In part 1, we were given a relatively basic pathfinding problem: how many tiles can you reach in exactly 64 steps? You are
allowed to backtrack. It's easy enough to use BFS (breadth-first search) to find all the squares that you can reach in <=64 steps, but which ones
can you backtrack to?

It turns out that each square has a **parity**: a tile can either be reached in an even number of steps or an odd number of
steps, but there are NO tiles that can be reached in an odd number of steps through one path, and an even number of steps
through a different path.

So the solution to part 1 is as simple as using BFS to find the distances of the shortest paths from the centre to each tile, then just counting all the tiles
that can be reached in <=64 steps AND have even parity. But don't throw away your list of shortest paths, we'll need it.

## The second observation - The length we have to traverse

Part 2 asks you to do the same thing, but this time it's 26501365 steps instead of 64. Notice that's odd, not even, so we'll
have to flip parity. But the map has also been expanded: the map now repeats infinitely. You can imagine it to be an infinite
grid of squares, where each square is our input map.

26501365 isn't a random number. Our input is 131x131 tiles in size, and 26501365 = 65 + (202300 * 131). 65 is the number of
steps it takes to get from the centre of the square to the edge, and 131 is the number of steps it takes to traverse the whole
square. So if you traveled 26501365 steps in a straight line from the start, this is how far you'd travel:

![distance diagram](https://github.com/villuna/aoc23/assets/26054772/879f7ce5-edf3-4d1c-b4b3-6e0baeea42f0)

(By the way: we CAN walk this distance in a straight line. As it turns out, the centre row and column of your input will be completely empty, and there should be an empty diamond cut out of it too. This is a hidden piece of information about the input that allows us to make some of the assumptions we do later on, but I can't exactly justify why it works mathematically, just yet).

This means the squares that you can travel to make up a diamond that cuts through a bunch of input squares in this sort of formation (this diagram has n=2 instead of n=202300, but it's the same principle):

![diamond diagram](https://github.com/villuna/aoc23/assets/26054772/0a523555-8960-4900-9ad5-2513d7ee3c8e)

So if we can count all the sections that are covered by our diamond, that might give us the solution.

## The first observation, part 2 - the parity of an input square

Remember how each tile has a parity? Look at the size of our input squares, 131x131. 131 is odd, which means that every time we cross over from one square to another, our parity changes. So for the starting square, we have to count all the odd numbered tiles, but for each square directly adjacent to it, we have to count the even tiles. And each square adjacent to them, we have to count odd tiles again. This creates a checkerboard pattern of even and odd input squares, like so:

![odd even diagram](https://github.com/villuna/aoc23/assets/26054772/aaef7b64-7282-4f84-bcd0-79c1b40a1ac6)

(Odd input-squares are the red O's, even input-squares are the teal E's). 

Can we figure out how many odd/even input-squares are in the diamond? If you draw out a few of these diamonds and count the odds and evens, you get this:

```
n = 0: 1 odd, 0 even
n = 1: 1 odd, 4 even
n = 2: 9 odd, 4 even
n = 3: 9 odd, 16 even
n = 4: 25 odd, 16 even
n = 5: 25 odd, 36 even
...
```

It's just square numbers, for some reason. Maybe if I write a full blog post about it I'll explore it further, but for now this is enough. For us, n=202300, which is even, so we can look at the even numbers and find out that there are (n + 1)^2 odd input-squares and n^2 even input-squares.

## Last problem - corners

So, we are almost there. We know how many odd/even tiles there are in a square, because of BFS. We know how many odd/even input-squares there are in the diamond, because there's a nice pattern. The only problem now is that there are some corners cut out of our squares:

![diamond diagram corners](https://github.com/villuna/aoc23/assets/26054772/c0100249-63ac-41b7-a75f-46ab063c21b6)

All the corners in purple have to be cut out of our square, all the corners in orange have to be added. Also, conveniently, the purple ones are odd and the orange ones are even.

For each of the 4 corners, there are (n + 1) purple (odd) ones, and n orange (even) ones. What these corners "represent" is all the tiles that are at a distance of >65 steps away from the centre of the input-square (recall that 65 is the distance from the centre to the edge of an input-square).

So finally, our equation looks like this:

![equation](https://github.com/villuna/aoc23/assets/26054772/8462bfaf-a45f-4c47-b5db-436f54b6a81c)

Which, in my solution, looks a bit like this:

```rust
// Visited is a HashMap<Coord, usize> which maps tiles in the input-square to their distance from the starting tile
// So read this as "even_corners is the number of tiles which have a distance that is even and greater than 65"
let even_corners = visited.values().filter(|v| **v % 2 == 0 && **v > 65).count();
let odd_corners = visited.values().filter(|v| **v % 2 == 1 && **v > 65).count();

let even_full = visited.values().filter(|v| **v % 2 == 0).count();
let odd_full = visited.values().filter(|v| **v % 2 == 1).count();

// This is 202300 but im writing it out here to show the process
let n = ((26501365 - (env.dim.0 / 2)) / env.dim.0) as usize;
assert_eq!(n, 202300);

let p2 = (n*n) * odd_full + ((n + 1) * (n + 1)) * even_full - ((n + 1) * odd_corners) + (n * even_corners);
```

And indeed, this gives us the correct answer.

## Further questions i want to explore

I'm not entirely sure why this geometric solution maps so perfectly to the test input. After all, the test input has all the rocks and et cetera! I'm certain that the weird diamond and cross that has been cut out of the input is part of it, but why????

On that note, why are those corners *exactly* the tiles that you can only reach in >65 steps from the centre, particularly when we're not actually entering most of these squares from the centre? There must be some symmetry here.

I'm extremely happy with how this geometric solution worked, but it was far from rigorous and I wanna think about it more. But for now, I must stop. thank you for reading