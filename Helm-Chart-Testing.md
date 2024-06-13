# Helm Chart Testing

Helm charts can be tested in many ways, so lets understand first _WHAT_ and _WHY_ we want to test. And then will see _HOW_ we can achieve that.

## Types of tests

In general, we want to do:

- file syntax validation (linting)
- chart logic validation (unit tests)
- deployment result validation (integration tests)

Complexity, time and price for tests are increasing with every next type because we require additional resources for development and execution.

But at the same time, every next type adds more chances to detect issues in earlier stages in the software development lifecycle.

### Linting

We need to be sure that we'll get a valid `yaml` document from our chart and `helm` able to render all templates successfully.

Linter might inform you that some required values were not specified, but on this stage this is expected and not so important.

These verifications are pretty fast and might be done inside your IDE on the fly.

During this phase, we might check that:

- rendered chart comply with `yaml` syntax standards.
- `Chart.yaml` has valid structure.
- `values.yaml` comply with [values schema](https://helm.sh/docs/topics/charts/#schema-files). 
    - fields should have defaults to define types.
    - some of fields might be marked as required.

### Unit

This type of tests verifies different combinations for input values and how they affect content in final yaml manifest. 

During this phase, we might check that:

- value `A` successfully overrides value `B`.
- value `A` generates specific yaml block.
- value `A` will not generate yaml block if `B` defined.
- chart fails in you specify `C` and `D` at the same time.

These tests are also pretty fast, but usually executed with separate command or as a pre-commit-hook.

### Integration

Both previous types can't guarantee that `helm install` will be successful. You still might get situation when:

- we reference non existent image.
- version of api in k8s manifest doesn't match with actual version in cluster.
- manifest itself contains wrong definitions.
- manifest should create CRDs that will be processed by another application.
- etc.

Other words, its easier to deploy and check, than write mocks.

From one side, this type of tests can validate whole chain of requirements with single run, but you need a working cluster for this.

## Tools overview

Out of the box [helm](https://github.com/helm/helm) provides functionality for linting and testing:

- `helm lint`
- `helm template`
- `helm test`

To make everything easier there is wrapper [chart-testing](https://github.com/helm/chart-testing) that under the hood also runs `helm` and `yamllint`:

- `ct lint`
- `ct install`

And also you can choose [helm-unittest](https://github.com/helm-unittest/helm-unittest) (yaml) or [terratest](https://github.com/gruntwork-io/terratest) (Golang) for unit testing.

## Lets Go

### Preparation

I assume we have running docker and k8s cluster somewhere, otherwise why we are here?

Lets install tools. My examples for `brew`

```shell
brew install helm chart-testing yamllint kubectl kubectx
```

> [!NOTE]
> Yes, you can press copy button and paste straight to the terminal. I don't know why people put `$` in front of command, [when it's single line](https://github.com/markdownlint/markdownlint/blob/main/docs/RULES.md#md014---dollar-signs-used-before-commands-without-showing-output)

Helm Unittest might be [installed](https://github.com/helm-unittest/helm-unittest?tab=readme-ov-file#install) as helm plugin

```shell
helm plugin install https://github.com/helm-unittest/helm-unittest.git
```

And lets create our test chart

```shell
mkdir -p charts && (cd charts && helm create cat-dogs)
```

### Linting

For basic linting you can use `ct` right out of the box. It will try to detect changed charts automatically.

> [!NOTE]
> I might omit some explanation, but everything I write here were found during careful reading `ct` [documentation](https://github.com/helm/chart-testing/tree/main/doc) :)

```shell
ct lint
```
```shell
Linting charts...

------------------------------------------------------------------------------------
No chart changes detected.
------------------------------------------------------------------------------------
All charts linted successfully
```

But we can add `--all` argument and run checks for all charts in `charts` directory.

```shell
ct lint --all
```

```shell
Linting charts...

-----------------------------------------------------------------------------------------------
 Charts to be processed:
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

Validation success! 👍
Validating maintainers...

-----------------------------------------------------------------------------------------------
 ✖︎ cat-dogs => (version: "0.1.0", path: "charts/cat-dogs") > chart doesn't have maintainers
-----------------------------------------------------------------------------------------------
Error: failed linting charts: failed processing charts
failed linting charts: failed processing charts
```

Looks not good! We don't have maintainers and don't want them. So we need yet another parameter...

Lets persist some `ct` settings in configuration file:

```shell
mkdir .ct -p
cat << EOF > .ct/ct.yaml
validate-maintainers: false
all: true
EOF
```

```shell
$ ct lint
Linting charts...
Version increment checking disabled.

------------------------------------------------------------------------------------------------
 ✔︎ cat-dogs => (version: "0.1.0", path: "charts/cat-dogs")
------------------------------------------------------------------------------------------------
All charts linted successfully
```

Looks better!

Lets add some requirements for [values schema](https://helm.sh/docs/topics/charts/#schema-files) and will run once again.

```shell
cat << EOF > charts/cat-dogs/values.schema.json
{
  "": "https://json-schema.org/draft-07/schema#",
  "properties": {
    "dogs": {
      "description": "How many dogs",
      "type": "string"
    },
    "cat": {
      "description": "Cat name",
      "type": "string"
    }
  },
  "required": [
    "cat",
    "dogs"
  ],
  "title": "Values",
  "type": "object"
}
EOF
```

`Values.cat` and `Values.dogs` should be mandatory now. So...

```shell
ct lint
```

```
[ERROR] values.yaml: - (root): cat is required
- (root): dogs is required

[ERROR] templates/: values don't meet the specifications of the schema(s) in the following chart(s):
cat-dogs:
- (root): cat is required
- (root): dogs is required
```

Nice, lets fix it

```shell
cat << EOF >> charts/cat-dogs/values.yaml
cat: ""
dogs: ""
EOF

ct lint
```

Success! But here is the thing, these values mandatory with empty defaults. We need to add [required](https://helm.sh/docs/howto/charts_tips_and_tricks/#using-the-required-function) function to our template. Lets modify labels section somewhere. I picked up `templates/service.yaml`

```yaml
metadata:
  labels:
    cat: {{ required "cat should be mandatory" .Values.cat }}
    dogs: {{ required "dogs should be mandatory" .Values.dogs }}
```

```shell
1 chart(s) linted, 0 chart(s) failed
engine.go:214: [INFO] Missing required value: cat should be mandatory
engine.go:214: [INFO] Missing required value: dogs should be mandatory

------------------------------------------------------------------------------------------
 ✔︎ cat-dogs => (version: "0.1.0", path: "charts/cat-dogs")
------------------------------------------------------------------------------------------
```

Notify, but doesn't fail. 

### Integration

Doesn't fail because we run linting only. Lets try to run integration test.

> [!WARNING]
> You need to have up and running k8s cluster. Use proper kube context!

```shell
kubectx docker-desktop # changeme
ct install
```

```shell
Switched to context "docker-desktop".

Installing chart "cat-dogs => (version: \"0.1.0\", path: \"charts/cat-dogs\")"...
Creating namespace "cat-dogs-jlw1wa710g"...
namespace/cat-dogs-jlw1wa710g created
Error: INSTALLATION FAILED: execution error at (cat-dogs/templates/service.yaml:6:12): cat should be mandatory
==============================================================================================================
```

Nice! If we want automatically [populate values for integration tests](https://github.com/helm/chart-testing/blob/main/doc/ct_install.md#synopsis), we can use `ci` directory inside charts directory.

> [!WARNING]
> Do not forget to add it to `.helmignore`

```shell
mkdir -p charts/cat-dogs/ci
cat << EOF >> charts/cat-dogs/ci/default-values.yaml
cat: "Vovkodav"
dogs: "alot"
EOF

ct install
```

```shell
....
-----------------------------------------------------------------------------------------
==> Logs of container cat-dogs-lnm43q4vir-test-connection
-----------------------------------------------------------------------------------------
saving to 'index.html'
index.html           100% |********************************|   612  0:00:00 ETA
'index.html' saved
-----------------------------------------------------------------------------------------
<== Logs of container cat-dogs-lnm43q4vir-test-connection
-----------------------------------------------------------------------------------------
=========================================================================================
Deleting release "cat-dogs-lnm43q4vir"...
release "cat-dogs-lnm43q4vir" uninstalled
Deleting namespace "cat-dogs-lnm43q4vir"...
namespace "cat-dogs-lnm43q4vir" deleted
Namespace "cat-dogs-lnm43q4vir" terminated.

------------------------------------------------------------------------------------------
 ✔︎ cat-dogs => (version: "0.1.0", path: "charts/cat-dogs")
------------------------------------------------------------------------------------------
All charts installed successfully
```


Yep. It works. Chart is deployable. In most cases `helm test` it's [just busybox with wget](https://helm.sh/docs/topics/chart_tests/) to check application endpoints. But `ct` will allow you to check upgradability from previous version, which is good even without any testing suites.

### Unit

TBC