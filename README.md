# AI security study trainer

A free, single-file practice app for AI security. It teaches a topic, tests you until you prove you know it, and brings back what you missed.

The topics cover common concepts involved in securing AI systems and can support preparation for different AI security certifications and professional learning goals.

Always check your chosen certification's official exam outline. This tool is a supplementary learning resource, not a substitute for official study materials.

## Use it

Open `index.html` in a browser. There is nothing to install and no account to create. Your progress stays in your own browser.

## What it does

- **Trainer:** one topic at a time, with an explanation for every option.
- **Examiner:** 10, 25 or 50 mixed questions, with feedback only at the end.
- **Mock exam:** 20, 40 or 80 questions, forward only and timed. You set the seconds per question.
- **Mastery:** a topic is verified after 4 correct in a row, or 8 of the last 10. Guesses and same-day repeats don't count.
- **Confidence check:** you mark each answer as sure or guessing, and the app lists what you were sure about but got wrong.
- **Spaced review:** missed questions return on a schedule.

The current question bank contains 102 questions across 17 topics in 5 areas.

## Add or change questions

The content is two JSON blocks inside `index.html`, with the ids `topics` and `questions`. In each question, the first option in `o` is the correct one, and `w` explains each option in the same order. The app shuffles the options.

## How it was made

I designed the learning approach and built the app and its questions with Claude, Anthropic's AI assistant. Key claims were checked against public sources such as NIST and OWASP. AI-generated content can contain errors. The material is provided for educational purposes and should be independently verified against authoritative technical documentation. If you find a mistake, please open an issue.

## Disclaimer

This is an independent educational project. It is not affiliated with, endorsed by, or sponsored by any certification body, training provider, or standards organization.

Any certification names or trademarks mentioned belong to their respective owners and are used only to identify relevant areas of study.

All practice questions and explanations are independently developed educational materials. They are not actual certification exam questions.

Please do not submit, reproduce, or distribute actual exam questions, remembered exam content, confidential materials, or proprietary training content.

This application does not guarantee certification success or replace official certification study resources.
