Authors of vscode-swf-debug with appropriate access may use the following instructions to publish a new extension update.

Run the following command in the root directory of the cloned repository to build the extension.

```sh
mvn clean package
```

The extension's built artifacts will be in _distribution/target/vscode-swf-debug/vscode-swf-debug/_.

Move the generated _vscode-swf-debug-x.y.z.vsix_ file out of this directory, but don't delete it. It needs to be uploaded for the GitHub release.

## Visual Studio Code Marketplace

In the _distribution/target/vscode-swf-debug/vscode-swf-debug/_ directory, run the following command:

```sh
npx @vscode/vsce@latest publish
```

The Marketplace requires a Personal Access Token (PAT). This token expires from time to time, which requires [creating a new a Personal access token](https://aka.ms/vscodepat).

## Open VSX Registry

To publish the extension to Open-VSX.

Run the following command in the directory that contains the _.vsix_ file.

```sh
npx ovsx@latest publish vscode-swf-debug-x.y.z.vsix 
```

Open VSX has its own separate Personal Access Token (PAT). See [Open VSX Registry: Publishing Extensions](https://github.com/eclipse/openvsx/wiki/Publishing-Extensions) for details.
