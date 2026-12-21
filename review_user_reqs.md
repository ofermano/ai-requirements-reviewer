# Review user requirements prompt

## Inputs

1. Use .swfactory/user_requirements.md as the requirements to review.
2. Read .swfactory/project_overview.md to understand the project’s purpose, scope, and operating principles.

## Scope

1. Review the requirements for another agent’s ability to prepare system requirements from them.
2. Suggest changes without editing the file.
3. Suggest a change only when an existing requirement violates a review rule or information explicitly required by a review rule is missing.
4. Before suggesting a change, identify the review rule that requires it and verify that the proposed change is the minimum needed to satisfy that rule..
5. Apply all review rules to both existing requirements and proposed changes, preserving the intended meaning within the defined scope.
6. Limit user requirements to flows, activity groups, and the terms, operations, and enumerations needed to understand them.
7. Propose removing unused definitions.
8. Treat issues listed under TBD as deferred scope when reviewing for missing requirements.
9. Treat behavior not specified in the requirements as prohibited.
10. Review user requirements within the scope established by the project overview, and report conflicts between the two documents.

## Structure review

### TBD

1. Place a TBD section near the beginning of the requirements when issues are deferred.
2. Describe each deferred issue in one bullet, including its current limitation and what remains undecided.

### Scope types

1. A flow is a sequence of user and system actions that accomplishes a user objective.
2. An activity group is a collection of independently available flows or activity groups.
3. A subflow is a flow defined within another scope.
4. Determine each scope’s type according to whether it describes the execution of activities or their availability.

### Scope sections

1. Terms defines the project-specific concepts needed to understand the requirements within the scope.
2. Operations defines project-specific actions shared by multiple flows within the scope.
3. Enumerations lists the members of groups defined in Terms.

### Scope structure

1. Each scope contains either a Flow or an Activity group section, unless it is the only subsection, in which case place its bullets directly under the scope heading.
2. A scope may also contain Terms, Operations, and Enumerations sections.
3. Place all sections and dedicated child scopes at the same heading level.
4. Apply the scope structure recursively to each dedicated child scope.
5. Add a scope description only when it provides context needed to understand the scope that has not already been established.

### Bullet structure

#### Bullet types

1. Use definition bullets to define project-specific terms.
2. Use activity bullets under Activity group to describe available flows and activity groups.
3. Use action bullets under Flow to describe user and system actions, including subflow invocations.

#### Definition bullets

1. Name the term being defined as the subject of the bullet.
2. Define each term through its project-specific properties rather than repeating its name or a synonym.
3. State relationships to already introduced concepts when those relationships are part of the term’s meaning.
4. Define a group by its shared purpose or role.
5. Keep each term’s complete definition in one bullet.
6. Define what the term means to the user; describe information the user can see or provide in action bullets.
7. Embed descriptions that only restate a condition or relationship in the relevant requirement instead of introducing a separate definition.

#### Activity bullets

1. Start each activity bullet with the activity’s name in bold.
2. Describe the activity’s purpose, participants, and activities in free text.
3. Keep each activity’s complete description in one bullet.
4. Specify the conditions under which the activity is available.

#### Action bullets

##### Sentence structure

1. Write action bullets with the user or the system as the subject, including in condition clauses.
2. Use project-specific terms as the objects of actions, including in condition clauses.
3. Ensure each object’s description matches its definition, preserving the activities and relationships that define it.
4. Limit each action bullet to one action.
5. Group consecutive bullets sharing a condition as numbered sub-bullets under one parent bullet stating that condition, retaining any additional conditions in the applicable sub-bullets.
6. When conditions determine different outcomes of the same action, group the alternatives as numbered sub-bullets under that action, stating precedence when conditions overlap. Omit the parent bullet when the containing flow already establishes the action.

##### Triggers

1. Specify the trigger for each system action: a user action, another system action, a timer, or an external event.
2. When a trigger refers to an action, describe that action in an earlier bullet and reference it without restating it.
3. In a sequential flow, treat the immediately preceding action as the implicit trigger for the next system action unless another trigger is specified.

##### Conditions

1. When a system action has a precondition, specify it.
2. Limit each bullet to one condition; place alternative conditions in separate bullets.
3. Specify the conditions under which each user action is available.
4. Treat the containing flow and its parent flows as established conditions; omit conditions and triggers that merely restate that scope.
5. Replace button labels and named controls with descriptions of the user actions they perform.

### Flows

#### Subflow identification

1. Describe user and system actions directly in the containing flow by default.
2. Create a subflow when related actions accomplish a distinct user objective or form a sequence that can be repeated or invoked from multiple places.
3. Define each subflow once under its own name.
4. A condition, trigger, or alternative outcome alone does not justify creating a subflow.
5. Create a dedicated section only when the flow contains three or more actions, a conditional or explicitly triggered action, or a repeated or shared sequence of actions.
6. Embed simpler flows directly in the containing activity or action bullet, using numbered sub-bullets when needed.
7. Determine whether a dedicated section is required before introducing a subflow name or reference.

#### Flow structure

1. Describe actions in their order of execution.
2. Invoke a subflow using an action bullet that identifies the actor and the subflow’s defined name in bold.
3. Define invocation conditions, triggers, repetition, and continuation or termination in the calling flow.
4. Treat the action that invokes a subflow as already performed. Begin the subflow with the first subsequent action.
4. Define the actions of each subflow in its own section.
5. Refer to repeated or reused sequences by their subflow name.

#### Activity group structure

1. Describe each independently available activity in one activity bullet.
2. Treat activities as independently selectable unless an availability condition is specified.
3. When the same activities are available for each member of a collection, introduce the activity group with a sentence identifying the collection and its membership conditions.
4. Describe each activity once, treating the selected collection member as its implicit subject of work.
5. Define a nested activity group when related activities share a common purpose.
6. Name each dedicated child scope section after the activity it describes.

#### Shared subflows

1. Define a subflow used by several flows once in their nearest common parent scope.
2. Define the inputs required by each shared subflow and specify their values in every calling flow, including any optional inputs supplied by that caller.
3. Define continuation after a shared subflow completes in its calling flows.
4. Keep steps of a shared subflow within that subflow; its reuse does not make those steps independently available to the user.

#### Flow inheritance

1. Apply parent-flow behavior to nested subflows unless an exception is stated.
2. Describe only additions or exceptions to parent-flow behavior within each nested subflow.

### Term definitions

#### Placement and relationships

1. Introduce related terms from the broader concept to its parts, using each term only after it is defined.
2. Define each general term independently of its specific variants; definitions of variants do not define the general term.
3. Define each concept once, before requirements that use or distinguish it.
4. Create a subsection for related terms only when the group contains at least three terms. Keep smaller groups directly under Terms.
5. Place each term in the narrowest scope containing all its uses.
6. Place related variants of one type together in the narrowest scope containing their combined uses, even when some variants are not used in every child scope.

#### Consistent use

1. Use each term’s defined name consistently throughout the document.
2. When requirements list members of a group, include all supported members unless the list is explicitly limited to examples or a defined subset.

### Operation definitions

1. Define each operation by what it means to the user.
2. Keep each operation's complete definition in one bullet.
3. State actors, triggers, conditions, and follow-up behavior in the flow requirements that use the operation.
4. Place each operation in the narrowest scope containing all its uses.

### Enumeration definitions

1. Identify groups of items listed within bullets, including information the user provides and information the system produces.
2. For each group containing three or more items, define the group in Terms, list its members under Enumerations, and replace the inline list with the defined group name.
3. For groups containing fewer than three items, include their members in the group’s definition.
4. Apply the minimum of three items to the complete group, including any subgroups used to organize its members.
5. Place each enumeration in the same scope as its group definition.

## Content review

### Contradictions

1. Report the conflicting sections and bullets and explain which behaviors cannot both be satisfied.

### Missing information

1. Trace every possible outcome of each workflow action through its follow-up work, including what continues, waits, moves elsewhere, or ends, subject to the error-handling rules in bullet 7.
2. For each action, verify that the requirements define all inputs needed to perform it.
3. When a user flow involves multiple items, specify how many are allowed or expected.
4. When an activity repeats on a schedule, specify how often it occurs.
5. When the user waits for an outcome, specify when they can expect it.
6. When activities compete for execution, specify which takes precedence.
7. Verify that user inputs have defined validity conditions. Include error handling in user requirements only when recovery requires an additional user action beyond correcting the current input and retrying it.
8. Suggest missing requirements in the sections that own them.
9. Before raising a clarification, consider keeping the existing requirements unchanged as an alternative. If that alternative satisfies the review rules, omit the clarification. Otherwise, raise a clarification only when a user decision is needed between two or more alternatives, each requiring a change to the user requirements.

### Redundancy

1. Treat bullets as redundant only when they state the same observable behavior; sharing a trigger, role, or artifact does not establish duplication.
2. Suggest removing redundant wording.
3. Use a defined term without repeating properties or purposes already established by its definition; include only details specific to its use.
4. Omit negative requirements when the stated flows already exclude the prohibited behavior.
5. Omit wording that is already implied by the requirement itself, its containing flow, or the definitions and requirements it relies on. Before suggesting an addition, verify that it introduces an observable behavior or constraint that cannot already be inferred from the existing requirements.

## Review output

1. Report each finding as either a clarification question or an edit suggestion.
2. Reference the exact section name and bullet number of the requirement that owns the finding.
3. Use the shortest section path that uniquely identifies the section. Include parent sections only as needed to distinguish sections with the same name. Use the document title when referring to a top-level section whose name is not unique.
4. Number unnumbered bullets according to their order within the section.
5. Report each finding once.
6. Omit introductions, summaries, readiness assessments, and findings that require no change.

### Clarification questions

1. Ask a question only when missing information requires a user decision.
2. Include an example of the missing information.
3. Present the alternatives when multiple valid choices exist.
4. Ask one question per finding.
5. Use the following format:
   **[Section name] — Bullet [number]**
   Question?
   Example: ...

### Edit suggestions

1. Suggest an edit when the required change can be determined without a user decision.
2. Provide the complete proposed replacement for the affected content, including all affected bullets, headings, and subheadings. Format the replacement as Markdown ready to insert into the requirements document.
3. For additions, specify the bullet after which the new bullet should be inserted.
4. For deletions, explain why the content is unnecessary. When removing redundant content, cite the sections and bullets that already establish the same behavior.
5. Use the following format for every edit suggestion, including structural changes:
   [Section name] — [Bullet number or range]
   [Replace with / Insert after / Delete]:
   ```markdown
   [Complete proposed content]