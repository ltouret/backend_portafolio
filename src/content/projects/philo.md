---
title: philo
summary: The dining philosophers problem in C, with one thread per philosopher, a mutex per fork and a monitor that catches a death on time.
stack: [C, POSIX threads, Mutexes]
date: 2022-01-03
repo: https://github.com/ltouret/philo
---

## What it is

The dining philosophers, a classic concurrency problem, written for 42 school. Philosophers sit around a table with one fork between each pair, and each needs both forks to eat. The program takes the number of philosophers, the time before one dies without eating, the time to eat, the time to sleep and an optional number of meals. It prints every action with a timestamp in milliseconds and stops at the first death or when everyone has eaten enough.

## Threads and forks

Each philosopher is a thread, and each fork is a mutex. A philosopher owns the fork on their left and points to their neighbour's as the right one, the last one wrapping around to the first.

If every philosopher picks up their left fork at the same moment, nobody gets a right fork and the table deadlocks. To avoid that, odd-numbered philosophers wait one meal's length before their first attempt, so neighbours start out of step.

With a single philosopher there's only one fork, so no thread is started at all. The monitor reports the death when the time runs out.

## Watching for a death

The main thread is the monitor. It loops over every philosopher, compares the time since their last meal with the time to die, and on a death sets a shared stop flag that every thread checks before its next action. The same loop ends the run once every philosopher has eaten the requested number of meals.

Timing is the hard part, since a death has to be reported right away. A single long `usleep` can overshoot, so the program sleeps in short slices and checks the clock between them.

## Where it stands

The stop flag, the meal counters and the last-meal times are shared between threads without a lock, so the monitor and the philosophers can read and write them at the same moment. Guarding them with a mutex is the missing piece.
