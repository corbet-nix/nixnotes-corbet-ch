# nixnotes

nixnotes is the personal-knowledge surface of the nix* family. It catalogues four kinds of
workload — capture surfaces (`streams`), file-backed notebooks, remote-page archives, and
stateless renderers — and exposes a nixidy module that declares them into nixk3s's app grammar.
It also provides host-side client policy for tools that read or write the same corpus.
Kubernetes rendering is delegated to nixk3s; this repository owns the catalogue knowledge, the
side and namespace rules, and the checks.

## Catalogue

`lib/engines.nix` defines four groups. Each entry records its side, at-rest store, image
repository, ports, state directories, probes, credentials, and other operational facts.

| Group | Entry | Side | Store | Format | Container port |
|---|---|---|---|---|---|
| `streams` | `memos` | `notes` | `database` | — | 5230 |
| `notebooks` | `silverbullet` | `notes` | `files` | `markdown` | 3000 |
| `archives` | `linkwarden` | `links` | `database` | — | 3000 |
| `renderers` | `quickchart` | `charts` | `none` | — | 3400 |

The three sides are separate namespaces: `notes` for content its owner wrote, `links` for
archived remote content, and `charts` for stateless renderers. A workload's side is read from
the catalogue; it is not a declaration option.

`lib/clients.nix` defines two client groups, `notes` and `links`, and both are empty.

## Flake outputs

| Output | Value |
|---|---|
| `nixidyModules.nixnotes`, `nixidyModules.default` | `modules/cluster.nix` |
| `nixosModules.nixnotes`, `nixosModules.default` | `modules/nixos.nix` |
| `systemManagerModules.nixnotes`, `systemManagerModules.default` | `modules/clients.nix` |
| `lib.clientsPolicy` | `modules/clients.nix` |
| `lib.cluster` | the cluster module |
| `lib.engines` | `lib/engines.nix` |
| `lib.clients` | `lib/clients.nix` |
| `checks.<system>.*` | the four checks described below |
| `formatter.<system>` | `nixfmt-rfc-style` |

The systems are `x86_64-linux` and `aarch64-linux`.

## Usage

The cluster module is composed into a nixidy environment alongside the nixk3s app grammar.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    nixidy.url = "github:arnarg/nixidy";

    nixk3s = {
      url = "git+https://git.corbet.ch/corbet-nix/nixk3s-corbet-ch.git?allRefs=1";
      inputs.nixpkgs.follows = "nixpkgs";
      inputs.nixidy.follows = "nixidy";
    };

    nixnotes = {
      url = "git+https://git.corbet.ch/corbet-nix/nixnotes-corbet-ch.git?allRefs=1";
      inputs.nixpkgs.follows = "nixpkgs";
      inputs.nixidy.follows = "nixidy";
      inputs.nixk3s.follows = "nixk3s";
    };
  };

  outputs = { self, nixpkgs, nixidy, nixk3s, nixnotes }: {
    nixidyEnvironments.example = nixidy.lib.mkEnv {
      pkgs = nixpkgs.legacyPackages.x86_64-linux;
      modules = [
        nixk3s.nixidyModules.apps
        nixk3s.nixidyModules.addressing
        nixnotes.nixidyModules.default
        ./values.nix
      ];
    };

    nixosConfigurations.host-a = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [ nixnotes.nixosModules.default ];
    };
  };
}
```

A declaration supplies the fleet facts; the catalogue supplies everything that is knowledge
about the software.

```nix
# values.nix — placeholders supplied by the consumer.
{
  nixidy.target.repository = "https://example.org/example-org/gitops.git";
  nixidy.target.branch = "main";

  nixk3s.appPlatform.hostPathNodeSelector = {
    "kubernetes.io/hostname" = "host-a";
  };

  nixnotes.platform = {
    notesNamespace = "example-notes";
    linksNamespace = "example-links";
    chartsNamespace = "example-charts";
    project = "example";
  };

  nixnotes.streams.jot = {
    stream = "memos";
    version = "0.0.0";
    store = "database";
    state.data.hostPath = "/srv/state/jot";
  };

  nixnotes.notebooks.wiki = {
    notebook = "silverbullet";
    version = "0.0.0";
    store = "files";
    createNamespace = true;
    state.space.hostPath = "/srv/state/wiki";
    credentials.login = {
      secret = "notes-secrets";
      key = "wikiLogin";
    };
  };

  nixnotes.archives.keep = {
    archive = "linkwarden";
    version = "0.0.0";
    store = "database";
    createNamespace = true;
    publicUrl = "https://keep.example.org";
    state.archives.hostPath = "/srv/state/keep";
    credentials = {
      database = { secret = "links-secrets"; key = "databaseUrl"; };
      session = { secret = "links-secrets"; key = "sessionSecret"; };
    };
  };

  nixnotes.renderers.charts = {
    renderer = "quickchart";
    version = "0.0.0";
    store = "none";
    scaling = "scale-to-zero";
    createNamespace = true;
  };
}
```

On a NixOS host, `nixosModules.default` installs the selected clients. On Arch, the policy
module publishes package lists for the host's own reconciler:

```nix
nixarch.packages.pacman = config.nixnotes.clients.archPackages;
nixarch.packages.aur = config.nixnotes.clients.aurPackages;
```

## Options

### `nixnotes.platform`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixnotes.platform.notesNamespace` | string | none (required) | Namespace for content its owner wrote. |
| `nixnotes.platform.linksNamespace` | string | none (required) | Namespace for archived remote content. |
| `nixnotes.platform.chartsNamespace` | string | none (required) | Namespace for stateless renderers. |
| `nixnotes.platform.project` | string | `"default"` | Delivery project for the Applications. |
| `nixnotes.platform.origin` | string or null | `null` | Declaring origin for nixk3s's band model; when set, workload slots are passed to the addressing layer. |

### Workload options

Each root is an attribute set keyed by workload name. The selector key and the shared options
are constructed by nixk3s's `mkConsumerModule`; this module adds `state` to the three stateful
roots and `replicas` to `renderers`.

Here `<root>` is `streams`, `notebooks`, `archives`, or `renderers`, and `<name>` is the
workload's attribute name.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixnotes.streams.<name>.stream` | enum: `memos` | required | Selects the stream catalogue entry. |
| `nixnotes.notebooks.<name>.notebook` | enum: `silverbullet` | required | Selects the notebook catalogue entry. |
| `nixnotes.archives.<name>.archive` | enum: `linkwarden` | required | Selects the archive catalogue entry. |
| `nixnotes.renderers.<name>.renderer` | enum: `quickchart` | required | Selects the renderer catalogue entry. |
| `nixnotes.<root>.<name>.version` | string | required | Image tag to run. |
| `nixnotes.<root>.<name>.store` | enum: `files`, `database`, `none` | required | Restates the catalogue's at-rest store; a mismatch fails evaluation. |
| `nixnotes.<root>.<name>.image` | string or null | `null` | Full image reference override; when unset, the catalogue repository and `version` are used. |
| `nixnotes.<root>.<name>.slot` | integer or null | `null` | Slot number claimed in the fleet address space. |
| `nixnotes.<root>.<name>.project` | string | `nixnotes.platform.project` | Delivery project for this workload. |
| `nixnotes.streams.<name>.exposure`, `nixnotes.notebooks.<name>.exposure`, `nixnotes.archives.<name>.exposure` | enum | factory default | Reachability class. |
| `nixnotes.renderers.<name>.exposure` | enum: `internal`, `nb` | `internal` | Reachability class; `public` is not a value. |
| `nixnotes.<root>.<name>.scaling` | enum: `always`, `scale-to-zero` | `always` | Scaling class. |
| `nixnotes.<root>.<name>.createNamespace` | boolean | `false` | Whether this workload anchors its side's namespace. |
| `nixnotes.<root>.<name>.adopt` | boolean | `false` | Whether delivery adopts objects already in the cluster. |
| `nixnotes.<root>.<name>.publicUrl` | string or null | `null` | Origin the software is reached at; the catalogue's required path is appended. |
| `nixnotes.<root>.<name>.identity` | string or null | `null` | Role name resolved against `nixk3s.appPlatform.identities`. |
| `nixnotes.<root>.<name>.probes` | attrs of probe budget | `{}` | Per-cluster probe budget overrides (`periodSeconds`, `failureThreshold`, `timeoutSeconds`, `initialDelaySeconds`) for catalogue-warranted probes. |
| `nixnotes.<root>.<name>.resources` | submodule (`cpuRequest`, `memoryRequest`, `cpuLimit`, `memoryLimit`) | all `null` | Container resource requests and limits; unset fields emit no resources block. |
| `nixnotes.<root>.<name>.env` | attrs of strings | `{}` | Extra plain environment variables. |
| `nixnotes.<root>.<name>.args` | list of strings | `[]` | Entrypoint arguments. |
| `nixnotes.<root>.<name>.credentials` | attrs of `{ secret, key }` | `{}` | Secret references keyed by catalogue credential role. |
| `nixnotes.<root>.<name>.envFromSecrets` | list of strings | `[]` | Secrets loaded wholesale into the environment. |
| `nixnotes.streams.<name>.state`, `nixnotes.notebooks.<name>.state`, `nixnotes.archives.<name>.state` | attrs of backing | `{}` | Backing for each catalogue state directory; stateful roots only. |
| `nixnotes.renderers.<name>.replicas` | positive integer | `1` | Replica count; `renderers` only. |

`state.<key>` entries:

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixnotes.<root>.<name>.state.<key>.claim` | string or null | `null` | Name of an existing PersistentVolumeClaim. |
| `nixnotes.<root>.<name>.state.<key>.hostPath` | string or null | `null` | Path on the node instead of a claim. |
| `nixnotes.<root>.<name>.state.<key>.hostPathType` | enum: `Directory`, `DirectoryOrCreate` | `Directory` | Whether a missing node directory is an error or is created empty. |

`credentials.<role>` entries:

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixnotes.<root>.<name>.credentials.<role>.secret` | string | required | Name of an existing Secret. |
| `nixnotes.<root>.<name>.credentials.<role>.key` | string | required | Key inside that Secret. |

### Reports

These are read-only values under `nixnotes`.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixnotes.bySide` | attrs of list of strings | read-only | Side to workload names. |
| `nixnotes.onDisk` | attrs of strings | read-only | File-backed workload to on-disk format. |
| `nixnotes.opaque` | list of strings | read-only | Workloads whose content only their own software can read. |
| `nixnotes.stateless` | list of strings | read-only | Workloads that keep no content. |
| `nixnotes.egress` | list of strings | read-only | Workloads that fetch remote content. |
| `nixnotes.dependencies` | attrs of list of strings | read-only | Services a workload needs and this repository does not run. |
| `nixnotes.slots` | attrs of unsigned integers | read-only | Workload to slot. |
| `nixnotes.clusterSlots` | attrs of unsigned integers | read-only (factory) | Factory slot report; equal to `slots`. |
| `nixnotes.renderedByGrammar` | list of strings | read-only (factory) | Workloads rendered through the app grammar. |
| `nixnotes.renderedDirectly` | list of strings | read-only (factory) | Workloads rendered outside the grammar; empty here. |
| `nixnotes.notRendered` | list of strings | read-only (factory) | Declared workloads not rendered; empty here. |

### Client options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixnotes.clients.notes` | list of enum (currently empty) | `[]` | Select notes-side clients; no value is accepted while the catalogue is empty. |
| `nixnotes.clients.links` | list of enum (currently empty) | `[]` | Select links-side clients; no value is accepted while the catalogue is empty. |
| `nixnotes.clients.selected` | list of attrs | read-only, internal | Resolved catalogue entries for every selection. |
| `nixnotes.clients.archPackages` | list of strings | read-only | Official Arch repository names. |
| `nixnotes.clients.aurPackages` | list of strings | read-only | AUR names. |
| `nixnotes.clients.nixosPackages` | list of strings | read-only | nixpkgs attribute paths. |
| `nixnotes.clients.unavailableOnNixos` | list of strings | read-only | Selected names with no nixpkgs derivation. |
| `nixnotes.clients.binaries` | attrs of strings | read-only | Catalogue name to installed command. |

## Integration with sibling repositories

| Direction | Repository | Role |
|---|---|---|
| Flake input | `nixk3s` | App grammar and the `mkConsumerModule` factory used to construct `modules/cluster.nix`. |
| Flake input | `nixidy` | Environment renderer; used by the checks and by consumers. |
| Consumed by | none | No sibling nix* flake lists this repository as an input. |

`nixk3s` is a construction-time input: the cluster module defines into `nixk3s.apps` and does not
render Kubernetes objects itself. Consumers compose `nixk3s.nixidyModules.apps` (and, when the
band model is in the render, `nixk3s.nixidyModules.addressing`) alongside this module. `nixidy`
is the renderer.

The archive catalogue entry declares an abstract `sql` dependency; this repository does not run
that service and does not take a database repository as an input.

## Checks and tests

`nix flake check` evaluates four checks for each declared system.

| Check | What it verifies |
|---|---|
| `clients-eval` | Evaluates `modules/clients.nix` through `lib.evalModules`: an empty selection resolves to empty lists on every published plane, both client groups refuse a name, and a tripwire fails if a package is assigned. It also asserts the cluster catalogue's structural invariants: four groups, sides, stores, formats, corpus and state agreement, single-writer, egress, authentication, probes, image coordinates, and notes. |
| `cluster-eval` | Renders the cluster module through nixk3s and nixidy. An empty surface defines no app; a control with one workload of each kind on all three sides renders; a tuned case covers `resources`, `identity`, and probe budget overrides; twenty declarations that must be refused fail; six declarations that must be unknown options fail; three refusal messages are asserted by content. |
| `cluster-render` | Parses the rendered manifests with `yq` and asserts mounts, backing, update strategies, namespaces, Secret separation, credential references, the joined public URL, ports, probes (including liveness/startup probes and budget overrides), resources, pod securityContext (`identity`), scaling, namespace anchors, Service fields, and that only Deployments, Services, Namespaces, and Applications are rendered. |
| `cluster-single-writer-render` | Replaces the notebook's node path with a claim and asserts the catalogue's `singleWriter` fact still renders `Recreate`, with the claim name preserved. |

The checks are wired in `flake.nix` and run through the real grammar and renderer. CI is defined
by `.forgejo/workflows/ci.yml`, which invokes `bash .ci/run-cached.sh`. The script accepts
`CHECKS=native,eval,list` or `CHECKS=native,list`; `native` builds the x86_64 checks, `eval`
evaluates every declared system without building it, and `list` shows the available checks. The
configured `verify` job selects `native` and `list` on a runner labelled `linux`.

`experiments/verify-upstream-coordinates.sh` is a separate manual script. It reads the image
repositories from `lib/engines.nix` and checks them against their registries; it requires `nix`,
`jq`, and `skopeo`, and is not part of `nix flake check`.

## Repository layout

| Path | Purpose |
|---|---|
| `flake.nix` | Flake outputs and the four checks. |
| `lib/engines.nix` | Cluster catalogue: streams, notebooks, archives, renderers. |
| `lib/clients.nix` | Client catalogue: notes and links, both empty. |
| `modules/cluster.nix` | nixidy module constructed by nixk3s's `mkConsumerModule`; defines into `nixk3s.apps`. |
| `modules/clients.nix` | Client policy and published package lists; also the Arch backend. |
| `modules/nixos.nix` | NixOS backend; installs the selected packages. |
| `checks/` | The four checks described above. |
| `examples/all/values.nix` | Placeholder values used by the render checks. |
| `experiments/verify-upstream-coordinates.sh` | Manual registry check for image coordinates. |
| `studies/` | Written-up findings that changed a decision. |
| `.ci/` | CI check selection and the cached runner script. |

## Status

The cluster catalogue contains one entry in each of its four groups. The client catalogue and
both of its groups are empty; the policy module is evaluated by `clients-eval`, and both host
backends are present, but no host package is claimed.

## Related projects

Part of the same independently-usable module family:

- [nixk3s](https://git.corbet.ch/corbet-nix/nixk3s-corbet-ch) — the app grammar this repository
  consumes, and the band model its slots answer to.
- [nixdb](https://git.corbet.ch/corbet-nix/nixdb-corbet-ch) — the database tier. The archive entry
  declares a `sql` dependency; this repository does not run it and does not take it as an input.

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
