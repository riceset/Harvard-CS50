<h1 align="center">CS50x</h1>

<p align="center"><b><i>My coursework from Harvard's Introduction to Computer Science.</i></b></p>

A collection of exercises, problem sets, and the final project from [CS50x 2021](https://cs50.harvard.edu/x/2021/). The repository records my progress through foundational computer science, programming, algorithms, and web development.

## Example: image processing

<p align="center">
  <img src="docs/assets/filter-original.jpg" width="48%" alt="Original CS50 yard photograph in color">
  <img src="docs/assets/filter-grayscale.jpg" width="48%" alt="Same photograph converted to grayscale by the C implementation">
</p>

Original course-provided sample (left), and actual grayscale output from the compiled C filter (right).

```sh
cd 4/pset/filter
make
./filter -g images/yard.bmp grayscale.bmp
```

The implementation averages the red, green and blue components of each pixel. A direct test of the project's `grayscale` function produced:

```text
Before: R=120 G=60 B=30
After:  R=70 G=70 B=70
```

See [helpers.c](4/pset/filter/helpers.c) for the implementation; grayscale and horizontal reflection are implemented, while the blur and edge-detection functions are unfinished.

## Coursework

| Section | Files |
| --- | --- |
| Week 1 | [Exercises](1/) |
| Week 2 | [Exercises](2/) |
| Week 3 | [Exercises](3/) |
| Week 4 | [Exercises](4/) |
| Week 5 | [Exercises](5/) |
| Week 6 | [Exercises](6/) |
| Week 7 | [Exercises](7/) |
| Week 8 | [Exercises](8/) |
| Week 9 | [Exercises](9/) |
| Ethics | [Notes and work](Ethics/) |
| Final project | [Final](Final/) |

Each problem set has its own requirements and execution instructions in the official course materials. Clone the repository to explore the implementation.

```sh
git clone https://github.com/riceset/Harvard-CS50.git
```

## Certificate

[CS50x certificate](https://cs50.harvard.edu/certificates/bd575551-1159-49e7-a81b-672d2526b34c)

<a href="https://cs50.harvard.edu/certificates/bd575551-1159-49e7-a81b-672d2526b34c"><img width="600" alt="CS50x course completion certificate" src="https://github.com/riceset/Harvard-CS50/assets/48802655/c794f6ca-eb62-48ce-a363-a66f6009be80"></a>

Course materials belong to CS50; this repository is a personal learning record. If you're taking the course, follow its academic honesty policy rather than copying solutions.

[MIT License](LICENSE).
