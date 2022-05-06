# 2022 May 7 ‒ 15

## [CircleCI issue: "Argument list too long"](https://support.circleci.com/hc/en-us/requests/109228)

I opened a ticket on May 5 about the mysterious failing CI and [CC'd](https://cmi-cnl.slack.com/files/UC8MW4M9T/F03EETTA0CT/_request_received___argument_list_too_long_) CNL@childmind.org on the original ticket. On May 6 I added this note:

> Note: I will be out of the office from 5 PM EDT 2022 May 6 ‒ 9 AM EDT 2022 May 16.
> 
> If responding to this issue during that timeframe, if possible, please respond to CNL@childmind.org to reach my whole team.
> 
> I don't know how access rights work on this support site, but I'm happy for anyone to have access to this thread.
> 
> Thanks,
> Jon

### Manual release in case CI still isn't working by the time we release

**AFTER** merge to `main` and `git tag`

#### Build and tag release images

(All run in root of repo)

##### main image

```BASH
docker build -t fcpindi/c-pac:release-v1.8.4 . Dockerfile
docker tag fcpindi/c-pac:release-v1.8.4 fcpindi/c-pac:latest
```

##### variant images

```BASH
for VARIANT in lite ABCD-HCP fMRIPrep-LTS
do
  docker build -t fcpindi/c-pac:release-v1.8.4-${VARIANT} . variant-${VARIANT}.Dockerfile
  docker tag fcpindi/c-pac:release-v1.8.4-${VARIANT} fcpindi/c-pac:latest-${VARIANT}
done
```

##### push to Docker Hub

```BASH
docker login -u ${DOCKER_HUB_USERNAME} -p ${DOCKER_HUB_PUSH}
for TAG in release-v1.8.4 latest
do
  docker push fcpindi/c-pac:${TAG}
done
for VARIANT in lite ABCD-HCP fMRIPrep-LTS
do
  for TAG in release-v1.8.4 latest
  do
    docker push fcpindi/c-pac:${TAG}-${VARIANT}
done
```

#### Tag docs version
**AFTER** making a release with release notes in https://github.com/FCP-INDI/C-PAC, in https://github.com/FCP-INDI/fcp-indi.github.io, give https://fcp-indi.github.io/docs/nightly/ a once-over to make sure nothings horribly amiss (it probably won't have the release notes for 1.8.4 yet, but that's cool for `nightly`, they'll show up on the next build, and they'll be there for the version tag and for `latest` after this step), create tag `v1.8.4-source` in branch `source`. If you make the tag locally, make sure you push it to GitHub. The CI should build and deploy the docs (~8 minutes)

## 1.8.4
### RBC
#### Distortion correction
* [topup test](https://gist.github.com/shnizzedy/08f614a2e209ffa95cf6cda980a2e0ab#file-data_config-ymlL5-L10) (waiting in queue on CUBIC)
* running 4 subs in `/media/ebs/UPenn` on AWS. (I'm not super-confident either of the distortion correction methods are doing the right thing yet for these data)
### Regression testing
* [Locations of test runs](https://gist.github.com/shnizzedy/0bf643363a7cffef3144331201c2a03e#file-runs-tsv)
  * [AWS](https://445781017767.signin.aws.amazon.com/console)

## Other
[Here](https://docs.google.com/spreadsheets/d/1aDrVcDkmxt0Sdss2JYC31d7dBhyWaKNQuoe47uXocTk/edit#gid=1386834576)'s my general to-do list, just in case there's something I forgot to include here