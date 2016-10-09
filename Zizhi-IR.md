Zizhi's intermediate representation (IR)

## Test case
    {
        "title": "test case's title",
        "description": "description of this test case (optional)",
        "sections": [
            <Section>
        ]
    }

## Section
    {
        "title": "section's title",
        "description": "description of this section (optional)",
        "actions": [
            <Action>
        ]
    }

## Action
    {
        "action": "action, please see supported action list",
        "string": "if action is type, this is what string to be typed",
        "matcher": <Matcher>
    }

## Matcher
    {
        "type": "matcher's type, please see supported type list",
        "identifier": "please see identifier",
        "parent": <Matcher>
    }