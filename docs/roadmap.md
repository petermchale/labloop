# LabLoop roadmap

1. **Move genomics support out of the core.** Keep shared prompts, the CLI,
   controller, and base report schemas domain-neutral. Put crossover goals,
   criteria, and instructions in the example config, which enables an optional
   IGV integration for launcher discovery, request schemas, rendering, and
   follow-up instructions. Use a common tool interface for requests and their
   evidence or errors. Test a generic task
   without an integration and a crossover task with IGV.
2. **Protect criteria from edits.** Enforce the prompts' ban on changing inputs.
   Project write access currently lets the actor or critic overwrite criteria in
   [`examples/crossover-focused.json`](../examples/crossover-focused.json).
3. **Introduce experiment branches and checkpoint commits.** Build on the
   recorded starting Git state by committing changes during each run. Make
   Git branches correspond to experiments so that success and failures (dead ends) can be tracked.
4. **Let scientists inspect and curate ontology definitions.**
   [Tony Seale](https://www.linkedin.com/posts/tonyseale_on-20-november-levent-alp%C3%B6ge-a-mathematician-share-7531822468555034625-hAMr/)
   argues that people must understand an ontology to steer the system it guides;
   [Veronika Heimsbakk's “On AI-generated Ontologies”](https://veronahe.substack.com/p/on-ai-generated-ontologies)
   emphasizes that domain experts must establish what concepts mean, beyond
   reviewing generated structures. Give scientists that control in LabLoop:
   show class definitions, usage counts, and examples in the evidence viewer;
   let scientists edit definitions through a CLI command that updates the
   Markdown class records; and include relevant definitions in agent prompts.
   Require a scientist to accept agent-proposed facts and scopes, and record
   their name on the change so each learned skill has a human owner:
   “The agent proposes the facts and the scopes; a person accepts, and their name
   goes on the change so a learned skill has an owner.”
   [Source video](https://www.youtube.com/watch?v=0uC6u0lJJl4)
5. **Validate the RDF graph with SHACL.** Define shapes for required properties
   and relationships, such as requiring a lesson to cite a record of type
   observation.
6. **Share a lab vault across project checkouts.** Let agents on laptops or
   HPC read and write project records through an authenticated API. Use a
   transactional database for concurrent runs, indexed keyword search, and
   immutable revisions. Graph queries trace lessons through observations to
   evidence. Record filepaths on protected HPC environments.
7. **Track provenance for auditing.** Use W3C PROV-O to link each processing
   step to its run, responsible lab member, inputs, and outputs. An auditor could
   see who processed a given file and trace the resulting files to that step. [W3C PROV-O](https://www.w3.org/TR/prov-o/)
8. **Publish vaults as Linked Data.** The project already owns `labloop.org` which could host a project webpage.
   Labs could host subdomains, e.g., `lab1.labloop.org` and `lab2.labloop.org`,
   at which they publish stable HTTPS identifiers for
   lessons, observations, and evidence, e.g., `https://lab1.labloop.org/id/<record-id>`.
   Serve a human-readable page or RDF description at each URL with links to
   related records. Agents could follow citations to evidence, and labs could
   link findings to records they replicate, challenge, or build upon.
   [Linked Data principles](https://www.w3.org/DesignIssues/LinkedData.html)
9. **Introduce an automatic curriculum.** See [Voyager's automatic curriculum](https://arxiv.org/html/2305.16291#S2.SS1) and
   [Russell and Norvig's problem generator](https://x.com/peter_t_mchale/status/2118882687855497265)
