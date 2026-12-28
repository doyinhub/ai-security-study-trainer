# AI security study trainer

A free, single-file practice app for AI security. It teaches a topic, tests you until you prove you know it, and brings back what you missed.

It is not tied to any one certification. The topics are common ground for anyone securing AI systems, so it can support study for different exams. Always check your own exam's official outline, because no general tool covers everything.

## Use it

Open `index.html` in a browser. There is nothing to install and no account to create. Your progress stays in your own browser.

## What it does

- **Trainer:** one topic at a time, with an explanation for every option.
- **Examiner:** 10, 25 or 50 mixed questions, with feedback only at the end.
- **Mock exam:** 20, 40 or 80 questions, forward only and timed. You set the seconds per question.
- **Mastery:** a topic is verified after 4 correct in a row, or 8 of the last 10. Guesses and same-day repeats don't count.
- **Confidence check:** you mark each answer as sure or guessing, and the app lists what you were sure about but got wrong.
- **Spaced review:** missed questions return on a schedule.

It has 102 questions across 17 topics in 5 areas.

## Add or change questions

The content is two JSON blocks inside `index.html`, with the ids `topics` and `questions`. In each question, the first option in `o` is the correct one, and `w` explains each option in the same order. The app shuffles the options.

## How it was made

I designed the learning approach and built the app and its questions with Claude, Anthropic's AI assistant. Key claims were checked against public sources such as NIST and OWASP. If you find a mistake, please open an issue.

## Please note

This is an independent study tool, not affiliated with or endorsed by any certification body. The questions are original practice items, not real exam questions. Please don't submit questions remembered from an exam.
