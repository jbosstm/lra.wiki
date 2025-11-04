Narayana LRA uses GitHub actions for continuous integration and PR testing.
The actions included are:
- [dependabot](https://github.com/jbosstm/lra/blob/main/.github/dependabot.yml): needed to bump dependencies' versions
- [workflows](https://github.com/jbosstm/lra/tree/main/.github/workflows):
> - [verify-format.yml](https://github.com/jbosstm/lra/blob/main/.github/workflows/verify-format.yml) to test the format and style of the code.
> - [lra-profile.yml](https://github.com/jbosstm/lra/blob/main/.github/workflows/lra-profile.yml) to run compilation and tests with different JDK versions
> - [jacoco-profile.yml](https://github.com/jbosstm/lra/blob/main/.github/workflows/jacoco-profile.yml) to test the code coverage