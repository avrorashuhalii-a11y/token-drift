# Token Drift

Token Drift helps design system designers find mismatches between Figma and code, see which components a change will affect, and record why a decision was made.

> Status: in progress. The demo will use fictional data.

## Who it is for

Designers who own a design system, especially when a company moves it from one product to another or builds it from a product that is already live.

## The problem

A color is updated in Figma, but part of the code keeps the old value. Nobody can tell whether the difference is a mistake or a deliberate choice, or what else will change if they fix it. For example, the primary blue in Figma is `#2557EF`, but the button in code still uses `#2563EB`.

## What you will be able to do

1. Compare design tokens from Figma and code.
2. See which components depend on a token.
3. Choose the Figma value, the code value, or mark the difference as intentional.
4. Record the reason for the decision.
