Below are notes taken during the community day. I have no doubt things were missed, but this should cover the broad strokes.

## Opening by David Sandilands and Ben Ford

### Agenda

Morning:

- Road to puppet 9
- OpenVox test pipeline
- Vox elections
- Vox onboarding
- Lightning talks
- David talking all things Perforce

Afternoon:

- Steering committee
- Security response team
- Governance
- Infrastructure

## Road to Puppet 9

### List was shared by David Sandilands

These are "ideas I have brought from Perforce (not commitments / rough notes with some repeats in here)"

Requirements

Essential Engineering Component Updates

- Ruby 3.4
- OpenSSL
- Other essential updates

Feature Removals

- Remove deprecated features (e.g. legacy facts)

YAML-Based Configurations

- YAML-based Puppetfile
- YAML-based manifests
  - Easier to learn compared to Ruby-based

Dual-Stack Support

- Full support for IPv4/IPv6, primarily fixing the host resource

Improved Functionality

- Enhanced noop functionality
- Finalize resources API to replace types/providers
- Structured kernel facts (FACT-3202)
- Move Solaris-related facts out of core into modules
- Clean up logging and stdout/stderr
- Oncreate() metaparameter for first/provisioning runs
- Cleanup cloud/virtualization facts for better structure
- Address breaking changes for Facter 5
- Remove legacy features to improve performance

New Features

2 / 7

- Alternative to Ruby for writing functions
- Better secrets management
- Multiple classifiers
- Integrate TRLink noop module into core language
- Trusted certificates management
- Efficient server-compiler setup
- Improved security for sensitive data
- Puppet Native Testing
- Puppet Data Service
- Enhanced classification
- OSP Installer
- Puppet containerization

Additional Considerations

- Explore integration with Ansible
- Statefulness of Puppet for collaborative work
- Simplify Puppet Native Testing
- Efficient server-compiler setup
- Improved security for sensitive data (edited) 

### Additional ideas and questions mentioned

- DNF5 as it is optional in RHEL 10 and part of Fedora now
- namespaced providers / types (really, all the things)
- depreciate using `cmd` as the default shell for `exec` on Windows in Puppet 9, switch default to `pwsh` / PowerShell in Puppet 10
  - This came up during Martin Alfke's talk on making exec safer later in the morning

### Discussion around all of this

- document HTTPClient that is built into Puppet / OpenVox
- talked yaml manifests and how it could be good if not taken too far - the goal would be to help ease people into using Puppet / OpenVox, not to bring the entire DSL to yaml.
- talked tooling that is built by Perforce & the community and how we should look to deduplicate those efforts
- talked about the idea of doing shared testing between Perforce and OpenVox to benefit us both
- talked about a testing framework and code being shared (I have lost context on this, maybe someone else can update it)
- Discussed what really needs testing, and how
- Talked about reviving Open Source Stewards at Perforce
- Talked about maybe gathering feedback via the people and orgs that used to be part of the Puppet Test Pilots program
  - Ben Ford and a couple of others said they may be able to help recreate / resurrect that list of contacts.
- Talked about how we work together on Puppet 9... but never really got an answer other than the language steering committee
  - This was really looking for how we work together even though there are three repos where work could be done: OpenVox repos, old public Puppet repos, private fork of Puppet repos inside Perforce

## Interesting side note on CfgMgmtCamp

The first Config. Mgmt. Camp was called Puppet Camp.

## OpenVox testing by Nick Burgan

- builds are done in containers on x86_64 and AArch64. Emulation is used when needed as well
- GitHub Actions is where testing and building is done.
  - GitHub now offers both x86_64 and AArch64 runners
- Work is being done to make builds reproducible
- Talked about how we need to keep the EL7 agent around as long as testing will continue to work

## Infrastructure and VMPooler by Gene Liverman

- Tim and I talked about how what we really need is money as opposed to most other kinds of donations since we can pool smaller amounts together to get larger ticket items
- I gave an overview of what VMPooler is and how it works
  - https://github.com/puppetlabs/vmpooler
  - https://github.com/puppetlabs/vmpooler-provider-vsphere
  - https://github.com/puppetlabs/vmpooler-provider-ec2
  - https://github.com/puppetlabs/vmpooler-provider-gce
  - https://github.com/puppetlabs/vmpooler-dns-gcp
- Deploying the above bits is done via https://github.com/puppetlabs/vmpooler-deployment
- Beaker hooks in via https://github.com/puppetlabs/beaker-vmpooler

## Vox Pupuli Elections

- PMC enforces code of conduct
- Vox uses lazy consensus model - PMC steps in when a decision cannot be made by this alone such as in the case of a tie
- PMC administers GitHub orgs today and handles on and off boarding
- I talked about the timelines for the election:
  - 3 weeks (at least) for nominations - we need at least 5 nominations
  - I said I'd get a blog post out about the elections during the week of 10 Feb. 2025 and then announce it on the mailing list as well

## Volunteers Needed

- onboarding: we need to make this better and a bit less nebulous
- socials
- press
- frontend web development: we need help making things prettier
  - Dana Doherty from Perforce is going to try to help with this
  - David Sandilands is going to see if this kind of contribution can be done during work hours by Perforce people

## Lightning talks

- I talked about using ruby in the Puppetfile
  - being done to help migrate to newer versions of Puppet and, eventually, OpenVox
  - Lots of discussion happened including Ben Ford talking about how we'd need to make a spec for the Puppetfile to keep it from continuing to be a place we can put raw ruby code
- Robert Waffen talked about [CRAFTY - Containerized Resources And Funky Tools (in) YAML](https://github.com/voxpupuli/crafty)
- Martin Alfke talked about ways we can make the `exec` resource safer and more idempotent by default
  - make a linter plugin
    - Martin is already working on this
  - use parameterized exec
    - `cmd` on Windows does not accept an array of strings to build a command from, but PowerShell does. This is why we would like to have the default changed in Puppet 10.
  - Utilize Ben Ford's [Itemize module](https://github.com/binford2k/binford2k-itemize)
- R.I.Pienaar showed off pctl (Puppet Control)
  - uses Choria under the hood
  - uses tarballs of puppet code much like you would in a `puppet apply` (decompressed, of course)
  - triggers all puppet runs every half hour BUT ensures that they only run at the desired concurrency... it just gets them all done as close to the half hour mark as the concurrency level permits
  - it generates run data for consumption by Prometheus node-exporter
  - it could, with a tiny bit of creativity, replace r10k
  - it is built with [Choria App Builder](https://github.com/choria-io/appbuilder)

### Community talk by David Sandilands

- we chan't change the past
- we make the future
- he talked about the current state of things between Perforce and the community
- talked Trusted Contributor Program
- Perforce will provide clear statements on the maintenance of all Puppet repos by the end of March 2025
- He's trying to get a Puppet Community Events calendar published by the end of Q2 that states where Perforce will have a Puppet presence over the next ~ year
- David then gave away a few copies of his book on Puppet 8

### Making the Community Day a hybrid event next year

[Betadots](https://www.betadots.de/) is going to sponsor, at a minimum, recording of the community day next year by professionals and, ideally, making it a hybrid event where remote people can participate as well

### Follow up by Alessandro Franceschi

- Alessandro had a quick chat to follow up on some things from his presentation the day before with a focus on the future of Tiny Puppet and its data driven model.
- he has a newer version that is mostly done, but not yet released
- outcome was that he should open a discussion post in GitHub

### Module release prep via CI

Vox Pupuli modules can now do all their release prep via CI thanks to a new GitHub Action

### Charlie Sharpsteen on MITMProxy

- [Inspecting Puppet Traffic with MITMProxy](https://gist.github.com/Sharpie/3add247bd45a9530c66710a8abf3053d)
- installable via pip3
- suggested running as a different user
- utilizes systemd-run
- runs as a transparent proxy
- use iptables to send traffic to the proxy
- has a web ui that is a lot like the request browser in a web browser
- it can intercept things part way through to see what happens when a request hangs, for example
- unlike tcpdump, it takes care of all the unwrapping of the request so you can see what is going on by having access to the cert and key of the system being proxied

### Language Server Steering Committee

- Will define a spec for the language
- Perforce and OpenVox will each have implementations of the spec
- Will initially contain 7 members representative of the community

### Security Team bootstrapping

I talked about where we are:

- Christopher Stith is helping bootstrap the team
- we need volunteers
- ideally, at least one person in each of US, EMEA, and APAC regions would be involved and have this work as part of their formal duties by their employer so that there is always someone able to respond quickly
- it was mentioned that we should establish links between OpenVox and the various security teams / vendors / individuals whose components are vendored into the AIO package that is the Puppet/OpenVox agent

## Breakout session for OpenVox

Shortly after lunch we split into two groups each in their own room: Puppet & OpenVox. Alex Fisher took some notes on that part that are available in https://github.com/voxpupuli/plumbing/issues/306