# Change log <font>keep up to date on the library changes</font>

<a name="2.2.0"></a>
## 2.2.0
<a name="2.2.0-summary"></a>

<a name="2.2.0-imagesloaded"></a>
### [imagesLoaded](https://github.com/desandro/imagesloaded) dependency
`v2.2.0` removes the [imagesLoaded](https://github.com/desandro/imagesloaded) library from the main `jquery.qtip.js` file in favour of a separate include, to allow for easier use with RequireJS and other AMD loaders.

If you were previously relying on the imagesLoaded plugin for proper positioning of tooltips with images within them, please make sure to include the `imagesLoaded.pkg.min.js` on your site **after** qTip2.

<a name="2.2.0-modal-backdrop"></a>
### Modal backdrop `position: fixed`
Starting with `v2.2.0`, the `Modal` plugin no longer uses dynamically updated `position: absolute` and `top`/`left` CSS attributes, and instead uses a `position: fixed` approach. The IE6 plugin has been updated to reflect this fact and compensate where needed.

<a name="2.2.0-tip-asymmetrical"></a>
### Asymmetrical tip dimensions fixed ([#558](http://github.com/qTip2/qTip2/issues/558))
`2.1.0` introduced a rendering issue with tips which had a wider width than height. This is now fixed in `v2.2.0`


<a name="2.2.0-changelog"></a>
### Changelog
- [9f26e61](http://github.com/qTip2/qTip2/commit/9f26e6186bbdd8e39a32144f0d960af5e09e52ba) - Remove imagesloaded requirement in AMD definition
- [251b874](http://github.com/qTip2/qTip2/commit/251b87441e908f3a2fa5def9855097a7aa99acb5) - Ensure BROWSER falls in the var statement, as it lies outside the local scope currently. Fixes [#557](http://github.com/qTip2/qTip2/issues/557)
- [e253a01](http://github.com/qTip2/qTip2/commit/e253a014bc2476409880ac8374db62e44196982b) - Enable strict mode, and fix global variable problems.
- [2990ac2](http://github.com/qTip2/qTip2/commit/2990ac2863598d1983f7ef8cc37d1c39e80de298) - Further global variable fixes
- [645aa4e](http://github.com/qTip2/qTip2/commit/645aa4e5224db2106ecc65bd1e3c5836f6628efc) - Fix bad reference to window element in modal, causeing backdrop not to show
- [110e58e](http://github.com/qTip2/qTip2/commit/110e58e48e2360228e676b931ef5b8f7b6534b08) - Attempt to fix issue [#558](http://github.com/qTip2/qTip2/issues/558)
- [fdd2fdd](http://github.com/qTip2/qTip2/commit/fdd2fddc7083e94ea037f2d188a115510e9aa0d1) - Ensure we bind events object events in assignEvents using _.bind, so they don't disppaer when unassignEvents is called
- [f3383c2](http://github.com/qTip2/qTip2/commit/f3383c2345109547cc6ded6dd49450a7b0bf3c3c) - Merge pull request [#560](http://github.com/qTip2/qTip2/issues/560) from thoughtless/tip-dimensions
- [6da0e5e](http://github.com/qTip2/qTip2/commit/6da0e5e74dfabdc7be013fc21c6ca38329d9bb2c) - Ensure events options context is set to tooltip, not the API
- [ab3c9fc](http://github.com/qTip2/qTip2/commit/ab3c9fc21aa9cc7cfce960b182b2f8a118df9cc9) - Ensure overwrite calls destroy immediately (with true param)
- [7cdf72f](http://github.com/qTip2/qTip2/commit/7cdf72f44e8830bb14df44a53c2844cdcd02cef0) - Fix wrong variable reference
- [a0ea0ad](http://github.com/qTip2/qTip2/commit/a0ea0add66d270acaf3d72cd8dd70de302ad1739) - Optimize initial rendering methods and related code. Fixes [#566](http://github.com/qTip2/qTip2/issues/566)
- [0534335](http://github.com/qTip2/qTip2/commit/05343351e888f09548f5ef9654a4d1f104234db7) - Fix disable method for unrendered tooltips. Fixes [#565](http://github.com/qTip2/qTip2/issues/565)
- [bb6b183](http://github.com/qTip2/qTip2/commit/bb6b1839735f7fcdd8a57d44aec46de5c40ea0c2) - Improved tip drawing and adjustment code. Fixes border issues with large tips.
- [7168b74](http://github.com/qTip2/qTip2/commit/7168b74b0ae889a900dc3653d16c34942d3d31c5) - Fix SVG variable declaration issue.
- [0f8ba5d](http://github.com/qTip2/qTip2/commit/0f8ba5d829c0e1ba0ccdfd80d342392a034f968b) - Remove redundant method
- [f3c2a67](http://github.com/qTip2/qTip2/commit/f3c2a67fd850d910d5e47f6925bf32b4ad45570d) - Fix some mouse positioning issues
- [4c24f80](http://github.com/qTip2/qTip2/commit/4c24f80ae4cdfb4d6f66eb017ee0864e31805f4f) - Make modal zindex base visible on $.fn.qtip object
- [888f841](http://github.com/qTip2/qTip2/commit/888f84129b663d5cc925b78a7f4f4741bb744234) - Fixup modal.js references to old $.fn.qtip.modal.zindex property change in last commit . Fixes [#568](http://github.com/qTip2/qTip2/issues/568)
- [022abe9](http://github.com/qTip2/qTip2/commit/022abe99500c8c5df6e833d52b752e79cc3af214) - Fix intCss() in Tips to take care of float value
- [7160a9e](http://github.com/qTip2/qTip2/commit/7160a9ec342259f9909036ca4c4dd4c76320cf33) - Fix nondelcared variable issue.. Fixes 569
- [c7d7283](http://github.com/qTip2/qTip2/commit/c7d7283fb4c301a301656d6f37e19e2322ed96fe) - Merge pull request [#570](http://github.com/qTip2/qTip2/issues/570) from raphaelMalie/patch-1
- [de46766](http://github.com/qTip2/qTip2/commit/de46766d390bd8858084a3d5495551ff51d427c1) - Re-add missing opera fix
- [98f071f](http://github.com/qTip2/qTip2/commit/98f071fe6863501051328958387766934f734861) - Replace dynamic size of overlay with a 100% width and height
- [76f4814](http://github.com/qTip2/qTip2/commit/76f481416da587198b3eff8501502eed04db393d) - Fix overlay Reference. Fixes [#574](http://github.com/qTip2/qTip2/issues/574)
- [df4c79c](http://github.com/qTip2/qTip2/commit/df4c79cb14c6e1169a20a86844bfdb8bb1856cc4) - Add common cloneEvent method to reduce code. Fix destroy issues.
- [6387058](http://github.com/qTip2/qTip2/commit/6387058469e3cf444222624e1461758747fb5f75) - Fix an issue where tip was not drawn smoothly on Retina display This fix resolved an issue in Chrome, where the tip is drawn pixelated on Retina displays, like the MacBook Pro Retina.
- [9f8c8ba](http://github.com/qTip2/qTip2/commit/9f8c8bab4d626638a91a0936b3665cbeb60f65b8) - Merge pull request [#581](http://github.com/qTip2/qTip2/issues/581) from egeriis/retina-fix
- [2dc46ca](http://github.com/qTip2/qTip2/commit/2dc46ca52b8aa3fcc730677841c7da60d303874d) - set('content.text', val) doesn't change content.
- [2b5520d](http://github.com/qTip2/qTip2/commit/2b5520d2e13b3777923fac73d5a5a4da98a45599) - Tips Plugin: backingStoreRatio fix
- [91da2b2](http://github.com/qTip2/qTip2/commit/91da2b20a9df0869e2724540adbf114174713a0b) - Fixed visibility
- [5ffe806](http://github.com/qTip2/qTip2/commit/5ffe806fb745c7255a866ea9ab0e1156ec25f524) - Merge pull request [#587](http://github.com/qTip2/qTip2/issues/587) from pYr0x/master
- [19e6dab](http://github.com/qTip2/qTip2/commit/19e6dab06dfa3625be267b56614191241d6be557) - Merge pull request [#585](http://github.com/qTip2/qTip2/issues/585) from collibra/patch-1
- [1d9577d](http://github.com/qTip2/qTip2/commit/1d9577ddd9131daa2ffd2736b821342b067415ad) - Fix undeclared variable
- [f455a17](http://github.com/qTip2/qTip2/commit/f455a1706ae841cf0ad95a6f87cf4d2119943259) - Fix .set() issue from previous pull request. Also add render checks to builtin checks
- [307699c](http://github.com/qTip2/qTip2/commit/307699c8016791b00b04aa79e29be8da4d007b6e) - Merge with previous fix
- [0aa5778](http://github.com/qTip2/qTip2/commit/0aa577804b88ef66ecd3e15acdc96a6d2f5d4f67) - Apply toPixel operator on circle/ellipse dimensions. Fixes viewBox issue on those elements. Fixes [#584](http://github.com/qTip2/qTip2/issues/584)
- [421299d](http://github.com/qTip2/qTip2/commit/421299d72b77fdf1e51a034a7754ab8bc5e0322b) - Ensure mouse object is present before using. Fixes [#573](http://github.com/qTip2/qTip2/issues/573)
- [86802ae](http://github.com/qTip2/qTip2/commit/86802ae7cf416e03f339555704702df085e25515) - Merge pull request [#575](http://github.com/qTip2/qTip2/issues/575) from raphaelMalie/master
- [b158927](http://github.com/qTip2/qTip2/commit/b158927ae5cc04fbfee24fc945f1826c173f1247) - Reworked SVG plugin with viewBox support. Fixes [#584](http://github.com/qTip2/qTip2/issues/584)
- [e99587d](http://github.com/qTip2/qTip2/commit/e99587d8b072722c03b84b0aaf0f4f7108067b1c) - Add fallback dimension calculations since baseVal throws an error if not defined.
- [d37e670](http://github.com/qTip2/qTip2/commit/d37e670cbd45001c7e05804892b1c6129fb09ec3) - Remove errant console.log
- [4073ba6](http://github.com/qTip2/qTip2/commit/4073ba601ef7bf00f83e8fe60d2e8babc12ce1f2) - Add source maps
- [254fd91](http://github.com/qTip2/qTip2/commit/254fd91ff067af95ef7a3cc91a6420ab41d368f7) - Ensure globals are flagg in JShint and fix errors (Fixes [#586](http://github.com/qTip2/qTip2/issues/586)). Fix ie6 plugin error
- [59888cb](http://github.com/qTip2/qTip2/commit/59888cb96351336b51c061372ac97ec5f6550d9d) - Remove odd comments on use strict statement
- [47fc11d](http://github.com/qTip2/qTip2/commit/47fc11d92a98c0f1534349ee86dbccaca0ef29e8) - Fix 'event' position target show.ready bug. Default to target element.
- [7b0fb95](http://github.com/qTip2/qTip2/commit/7b0fb958ca3d74d2d78ba9ba6cca7e6c4889ec5f) - Ensure border color is valid before setting as background. Fixes [#583](http://github.com/qTip2/qTip2/issues/583) tipsy-style tips.
- [c33e1fb](http://github.com/qTip2/qTip2/commit/c33e1fb42231bcf08b1509d1438474f3caa1a08d) - Update imagesloaded
- [180e01b](http://github.com/qTip2/qTip2/commit/180e01b0fc12bc44e512ff3449010224938c7f8f) - Remove errant console.log in tips file
- [53e0ea6](http://github.com/qTip2/qTip2/commit/53e0ea65c63431646487157094c382dae1a2f2b0) - Ensure trailing commas in coords doesn't break positioning. Fixes [#582](http://github.com/qTip2/qTip2/issues/582)
- [06d9d2d](http://github.com/qTip2/qTip2/commit/06d9d2d689cd4da7b18b14192df13a406f54e02b) - Add common _bindEvents method to ensure initial event bindings function identically to subsequent calls. Fixes [#596](http://github.com/qTip2/qTip2/issues/596)
- [9bd6268](http://github.com/qTip2/qTip2/commit/9bd6268249efc9fe45035747cce4749ff29f92d9) - Fix old .solo check on event in modal plugin. Fixes [#599](http://github.com/qTip2/qTip2/issues/599)
- [ffd8e58](http://github.com/qTip2/qTip2/commit/ffd8e58a5323af0deccb0a9d8ed763b8f7353516) - Fix issue wit hstatic viewports not adjusting tooltip positions. Fixes [#499](http://github.com/qTip2/qTip2/issues/499)
- [1d8ddbe](http://github.com/qTip2/qTip2/commit/1d8ddbeb977b4662fc8d238dd6b1eb83fe5a4fe3) - Small fix to last commit that caused regression
- [ce96f79](http://github.com/qTip2/qTip2/commit/ce96f7907d7b688ce89dc4950ce2861b21722e3f) - Update README.md
- [e6d2d3f](http://github.com/qTip2/qTip2/commit/e6d2d3fed1e3c7136e2f82bd4c0a2df34f735e23) - Remove errant console.log
- [06b3d79](http://github.com/qTip2/qTip2/commit/06b3d791b12d1782ba1647959cecb400a6e119ad) - Fixes [#605](http://github.com/qTip2/qTip2/issues/605) target: mouse issue with missing pageX/pageY coords. Remove errant console.log
- [bc22ba0](http://github.com/qTip2/qTip2/commit/bc22ba07eb9e15b7e9113a1e2316649618671859) - Handle destroy calls in hide/show events gracefully. Fixes [#609](http://github.com/qTip2/qTip2/issues/609)
- [a9e2646](http://github.com/qTip2/qTip2/commit/a9e26468ce9c86543000b820e9caa0529e7936e8) - Fix 'shift' adjustment when using 'center' type.
- [7e952ed](http://github.com/qTip2/qTip2/commit/7e952ed0ad3eca9addcc770307a9f8b562af8b2e) - Updates imagesLoaded .Expose QTip class via $.qtip. Abstract Deferred methods into new prototype methods to allow overrides for older jQuery versions
- [dc58f0a](http://github.com/qTip2/qTip2/commit/dc58f0aa501f2da54da7c32d2ceb52a6f42599a3) - Use empty() rather than .children().detach(), since it doesn't filter out text nodes.
- [b477e7e](http://github.com/qTip2/qTip2/commit/b477e7e86e1abb463a0fa85d8b14b1e43cff1f74) - .disable() now toggles only if 'toggle' is given as param. Disables by default. Fixes [#597](http://github.com/qTip2/qTip2/issues/597)
- [b239169](http://github.com/qTip2/qTip2/commit/b2391691e2789589494f77f1cc0e8b1da73ba599) - Added packaged imagesLoaded file
- [55c86fd](http://github.com/qTip2/qTip2/commit/55c86fd78f92aae9959efe9d1b66e0568c144af7) - Remove un-minfied packaged imagesLoaded file from dist
- [8749471](http://github.com/qTip2/qTip2/commit/87494719a24428f500a28493a05179589e49455c) - Update to new imagesLoaded return syntax
- [9c3ba18](http://github.com/qTip2/qTip2/commit/9c3ba183d3db640e2e0fa289a78810df485c63ae) - Update imagesLoaded
- [26ef1a3](http://github.com/qTip2/qTip2/commit/26ef1a38c7c6d4d230ebcce3b175e8ab8f5e0ef2) - Fix bower path
- [cf67c1f](http://github.com/qTip2/qTip2/commit/cf67c1f9f24b3c5ea46947fab80cb0a8a9f67461) - Use :visible filter instead of checking offsetWidth


<a name="2.1.1"></a>
## 2.1.1

<a name="2.1.1-summary"></a>
### Bug fixes

- Fixed negative tip offset on 'center' positions ([#556](http://github.com/qTip2/qTip2/issues/556))
- Fixed error when using both title and position ([#511](http://github.com/qTip2/qTip2/issues/511))
- **Fix bower.json** - Fixes `bower install qtip2` command ([#550](http://github.com/qTip2/qTip2/issues/550))

<a name="2.1.1-changelog"></a>
### Changelog
- [d017a4e](http://github.com/qTip2/qTip2/commit/d017a4e41be29638eb2692078c6ccf8fa095abf4) - Add travis header to README.md
- [107be86](http://github.com/qTip2/qTip2/commit/107be8699f9a29afa92a527bb4cae759a43b3a19) - Add Travis YML file
- [a7a4a72](http://github.com/qTip2/qTip2/commit/a7a4a72d711b22fef90edae958d83f9b04785371) - Fix travis YML file format
- [7f57e37](http://github.com/qTip2/qTip2/commit/7f57e37265510f69025f544d48f995e1580d3ad5) - Fix bower.json
- [f573904](http://github.com/qTip2/qTip2/commit/f573904bd28a7dec54749f1c63c696137ae2889c) - Update tips.js
- [303110f](http://github.com/qTip2/qTip2/commit/303110ff082c6dc1f3a9aa876560740e963833c3) - Merge pull request [#553](http://github.com/qTip2/qTip2/issues/553) from Netrumble/patch-1
- [3e5d711](http://github.com/qTip2/qTip2/commit/3e5d71117169822b8f1719df96f822b947a55e1e) - Fix negative tip offset on 'center' positions. Fixes [#556](http://github.com/qTip2/qTip2/issues/556)

<a name="2.1.0"></a>
## 2.1.0
<a name="2.1.0-summary"></a>

<a name="2.1.0-requirements"></a>
### jQuery 1.5.1+ requirement
2.1 and above now requires jQuery **1.5.1** or above, and makes extensive use of the [Deferred Objects](http://api.jquery.com/category/deferred-object/) specification, used in various new features discussed  below.

<a name="2.1.0-jquery"></a>
### jQuery 1.9.x and 2.x support
qTip2 now supports both jQuery 1.9.x and 2.x releases natively, with removal of the `$.browser` checks in favour of more standardised checks.

<a name="2.1.0-dependancies"></a>
### [imagesLoaded](https://github.com/desandro/imagesloaded) dependency
2.1 has removed the use of the custom image load detection script and replaced it with the standard [imagesLoaded 3.0](https://github.com/desandro/imagesloaded) plugin by [Desandro](https://github.com/desandro), making use of it's [Deferred Object](http://api.jquery.com/category/deferred-object/) implementation to good effect.

If you're using the imagesLoaded plugin on your page already, either within your own code or as a dependency for another plugin, qTip2 will tabke advantage of it. If you're not, make sure to include it,
with instructions available here: https://github.com/Craga89/qTip2/wiki/Getting-Started

**Please consult the [Dependencies issues](https://github.com/Craga89/qTip2/issues?labels=Dependancies&page=1&state=closed) for further information on known bugs**

<a name="2.1.0-ajax"></a>
### AJAX plugin removal
The [AJAX plugin](./AJAX) has now been removed and it's functionality deprecated. AJAX requests can (and should) now be made via a regular [$.ajax()](http://api.jquery.com/jQuery.ajax/) call within a function call. 

Please consult the [Content Guide](./Content-Guide#xmlhttprequest-ajax) for further information and demonstrations.

**Please note:** *For now your old `content.ajax` code will automatically be converted to the correct syntax, but the `content.ajax` option is now deprecated and will likely be _removed_ in a future release. Please convert your code to the new syntax to avoid breakages!*

<a name="2.1.0-contenttitle"></a>
### `content.title` Object deprecated
`content.title.text` and `content.title.button` have been deprecated and expanded out into `content.title` and `content.button` respectively. Supplying `content.title` as an object containing `text` and `button` keys will be *automatically converted* to the new syntax.

**Please note:** *For now your old `content.title` object will automatically be expanded to the correct syntax, but is now deprecated and will likely be _removed_ in a future release. Please convert your code to the new syntax to avoid breakages!*

<a name="2.1.0-titleajax"></a>
### `content.title` AJAX support
Thanks to the deprecation of the AJAX plugin (discussed above), you can now use the same `.ajax()` syntax used for grabbing content for the title too! Consult the [Content Guide](./Content-Guide#xmlhttprequest-ajax) for further information and demonstrations.

<a name="2.1.0-svg"></a>
### SVG complex shape support
qTip 2.1 now supports proper boundary detection on all standard [SVG 1.1 shapes](http://www.w3.org/TR/SVG/shapes.html), matching previous support for similar shapes in the [Imagemap plugin](./Imagemap).

<a name="2.1.0-bower"></a>
### Bower
Added qTip2 to the [bower repository](http://sindresorhus.com/bower-components/).

<a name="2.1.0-grunt"></a>
### Grunt 0.4
2.1 now uses the latest [Grunt](http://gruntjs.com/) version and associated modules. If you're creating [custom builds](./Custom-build) you'll need to read the [Getting Started](http://gruntjs.com/getting-started) guide for information on changes, as well as the [custom builds](./Custom-build) guide.

<a name="2.1.0-changelog"></a>
### Changelog
- [7e0c3a8](http://github.com/qTip2/qTip2/commit/7e0c3a8d7c0c5c7296c5e12c858c9a482929bd35) - Reference availability on CDNJS
- [b5360ad](http://github.com/qTip2/qTip2/commit/b5360ad7623b36c29d1814c7d1867eab6cd40fe1) - Merge pull request [#450](http://github.com/qTip2/qTip2/issues/450) from mariusbutuc/master
- [9186d48](http://github.com/qTip2/qTip2/commit/9186d488a98d636ee72cf7f3f6ceac5818609623) - Much better versioning and hooks removal.
- [f353706](http://github.com/qTip2/qTip2/commit/f353706b3cb5069dda205b9fed92eb1cc267583f) - Add border-radius to titlebar element of qtip-rounded class.
- [26f78e9](http://github.com/qTip2/qTip2/commit/26f78e96a71374aa0119ba91bbdffb25e12d4648) - Fixed problem with event ordering that fixes [#456](http://github.com/qTip2/qTip2/issues/456).
- [5b88572](http://github.com/qTip2/qTip2/commit/5b88572a6de0c5e626608a7fe2add1e90cbb3c8e) - Ensure we bind to scroll event of position.container as well as viewport for correct positioning. Fixes [#454](http://github.com/qTip2/qTip2/issues/454)
- [bcb3ae2](http://github.com/qTip2/qTip2/commit/bcb3ae2688add36fdf0756b4d751a730aca35e57) - Update builds.
- [386da94](http://github.com/qTip2/qTip2/commit/386da943ed5b233b2fd984c4444eecf136aecc77) - Allow show.solo to accept a jQuery selector. Closes [#452](http://github.com/qTip2/qTip2/issues/452)
- [d6d5523](http://github.com/qTip2/qTip2/commit/d6d55233100c28e3524df9005bbd821653b345f1) - Update src/core.js
- [22d8628](http://github.com/qTip2/qTip2/commit/22d86284607f404c40f6f3f7c83c8198a4d5be41) - Merge pull request [#464](http://github.com/qTip2/qTip2/issues/464) from rafalbigaj/master
- [e368cc0](http://github.com/qTip2/qTip2/commit/e368cc079c5a7e9098f19f383621fa89e392caa4) - Remove need for $.browser using custom IE detection plugin
- [c2b22a2](http://github.com/qTip2/qTip2/commit/c2b22a2e93113168a4a26afb04f22e819a3c3c3b) - Remove code from previous commit that wasn;t meant to be there
- [73551a9](http://github.com/qTip2/qTip2/commit/73551a9e077abbb8797709470ce22143fe49ec1c) - Fix $.cleanData recursion issue by using .one instead of .bind for 'remove' event
- [ff7ae53](http://github.com/qTip2/qTip2/commit/ff7ae53ea689c61a1e59624fe74689e36c541e89) - Fix silly square bracket access using dot notation
- [772eb68](http://github.com/qTip2/qTip2/commit/772eb68d17390ff88a9e9add7cd9f342ad2bb92f) - Better destroy improvements to re-allocate memory properly
- [3d9d134](http://github.com/qTip2/qTip2/commit/3d9d1345df1ca50e774e1f70ba8c2df285e0293d) - Much improved modal functionality. Split Overlay and per-tooltip functionality out
- [68e636f](http://github.com/qTip2/qTip2/commit/68e636fd744a9aae1566204c9d187136b886a986) - Move constants out into global scope
- [cb6ec62](http://github.com/qTip2/qTip2/commit/cb6ec620db8553577a6627d6d178fac81b4527a1) - Merge
- [0409af9](http://github.com/qTip2/qTip2/commit/0409af9e408fab84a2e8868a2b33f596806b71a9) - Fix hide.leave problem with IE. Fixes [#466](http://github.com/qTip2/qTip2/issues/466)
- [b9d64f2](http://github.com/qTip2/qTip2/commit/b9d64f226f16e18239fd316eafab526d6d0c9622) - Add ability to prevent reposition on container/document scroll using position.adjust.scroll
- [fa2edeb](http://github.com/qTip2/qTip2/commit/fa2edebeb82d52390ae217215397bdcc1f2b4c03) - Fix 'center' tip adjustment issue when using shift viewport repositioning. Fixes [#457](http://github.com/qTip2/qTip2/issues/457)
- [60a993a](http://github.com/qTip2/qTip2/commit/60a993a617dcea0fb495937956fee042a975a71e) - Fix tip border issue due to missing canvas styling
- [e037932](http://github.com/qTip2/qTip2/commit/e0379329fe7cac194a9824222455afd460fe2c04) - Add Opera hack to ensure correct positioning of tip. Fixes [#367](http://github.com/qTip2/qTip2/issues/367)
- [d173478](http://github.com/qTip2/qTip2/commit/d173478bfdff17f853e4bbc9bc68be1acf20d574) - Make destroys non-immediate by default, hiding first then destroying. Ensure we call .toggle on modal overlay when destroying. Also ensure we remove current reference to tooltip on toggle if it has been destroyed.
- [ddc892a](http://github.com/qTip2/qTip2/commit/ddc892a63bb6e38508b1b8242c9074c78ffb12c2) - Fix modal overlay reference bug. Fixes [#471](http://github.com/qTip2/qTip2/issues/471), thanks MaklaCof
- [35996e3](http://github.com/qTip2/qTip2/commit/35996e3347b98e9272cd117b8fcd009fd474268b) - Set rendered flag to false when destroying too.
- [a546127](http://github.com/qTip2/qTip2/commit/a5461277f313193ce69fa4d186f63b999e224241) - Add much better image load detecion using stripped down version of David DeSando's plugin. Also make comments look better.
- [2e2bf7f](http://github.com/qTip2/qTip2/commit/2e2bf7f1ac965f1ef08ae426553cb8e13ccb0129) - Potential fix for max-width viewport issues
- [b5a5d0c](http://github.com/qTip2/qTip2/commit/b5a5d0c8f55d8b473d218d4cdd8ffe219d34e379) - Fix missing event argument
- [bb0c2f4](http://github.com/qTip2/qTip2/commit/bb0c2f455211bd1ef2f889e7b568e2afb9154636) - Fix destroy methods render check. Fixes [#476](http://github.com/qTip2/qTip2/issues/476)
- [557ecb5](http://github.com/qTip2/qTip2/commit/557ecb57a5cdfa22532dd8d042243a7c2e0458be) - Remove ui-tooltip padding and box-shadow by default, and get rid of redundant .qtip selector
- [8fdd636](http://github.com/qTip2/qTip2/commit/8fdd63690931fa433c24b84b52fe479f18745821) - Ensure we also adjust for parent offsets even when using SVG/Imagemap plugin.
- [cf0d46d](http://github.com/qTip2/qTip2/commit/cf0d46d862348598a175696973bc4f9f94b6e42c) - Fix position undefined issue when using  as target
- [5f7251b](http://github.com/qTip2/qTip2/commit/5f7251bf1016cac8a3d6bbfe1823e1f327207ef5) - Fix logic error with previous commit.
- [8cb432d](http://github.com/qTip2/qTip2/commit/8cb432d6a327d8299a0208e1404c51949617ae44) - Use regular .attr() over getAttribute to prevent issues with non-DOM elements being passed to cleanData
- [85e01f5](http://github.com/qTip2/qTip2/commit/85e01f5dcc9d5f609aedf1bbab3060aad07eddd0) - Re-build dist
- [aed4705](http://github.com/qTip2/qTip2/commit/aed4705d2454c056f576a52bb47728c4dfdca1c5) - Better destroy handling. Ensure we always hide even if FALSE is returned in a hide callback, is we're currently destroying.
- [3a13ed8](http://github.com/qTip2/qTip2/commit/3a13ed8d6c9149366d16d90b121e9369575c9ce9) - Fix issue with modal plugin and using window as target
- [a1619f8](http://github.com/qTip2/qTip2/commit/a1619f8aac392ec9d828553eee20dd29f6a6ef22) - Add line-height to title button to fix text offset issue
- [02d2226](http://github.com/qTip2/qTip2/commit/02d2226e0476945255ccdd043a47cdc8a137ce9a) - Fix duplicate destroy call issue by using .one
- [be61548](http://github.com/qTip2/qTip2/commit/be6154836ae814c3af291b8ed25b82c309923be0) - Ensure no methods proceed if tooltip is destroyed.
- [9d6c0fb](http://github.com/qTip2/qTip2/commit/9d6c0fb46f5caac6c23ed234999d452d98a7fde6) - Remove errant console.log(s)
- [d7cd5ba](http://github.com/qTip2/qTip2/commit/d7cd5baadb95470b3127aa5608a4995ce2d57de2) - Update to the tips plugin. Fixes odd positioning bugs and adds much better color/border/radius detection
- [1203cfc](http://github.com/qTip2/qTip2/commit/1203cfc4f70ef62452225f8915475205cac09eb0) - Ensure the tip position never goes more than -border
- [a52de79](http://github.com/qTip2/qTip2/commit/a52de7953ffc38650bcdacd24e6f5145d03a1073) - Store mouse positions on a per tooltip basis, to prevent issues with positioning across multiple instances
- [d8d0bf5](http://github.com/qTip2/qTip2/commit/d8d0bf52f9183126d9f0c7441db7208e7c06c383) - Deprecate content.title object in favour of content.button and content.title
- [227c6bb](http://github.com/qTip2/qTip2/commit/227c6bb4965ce1c8aa9207316159c3fa9978f27d) - Update wiki about content.title{} deprecation and fix tips plugin reference
- [42dd48d](http://github.com/qTip2/qTip2/commit/42dd48d0706b8a61a569a4eb53008de3e450ee8b) - Add grunt-jquery-json package and add validatee jquery JSON plugin package file.
- [272f009](http://github.com/qTip2/qTip2/commit/272f009717d63aa3f85a50625df8d783832a3a14) - Fix spelling error in package file
- [a2ebfe2](http://github.com/qTip2/qTip2/commit/a2ebfe28246d90f7abb8b1422520139a4f197fa6) - Ensure we focus the tooltip regardless of if the state changed or not when toggling.
- [70d3bfc](http://github.com/qTip2/qTip2/commit/70d3bfc5987fef4e5bcd0cd97a400615d7d4e786) - Grunt 0.4, add imagesloaded dependancy and bump required jQuery to 1.5
- [b25bdc3](http://github.com/qTip2/qTip2/commit/b25bdc30ae36ed5811ef0cca1378eff21d243404) - Re-add basic grunt task and add new all task
- [fd1f20a](http://github.com/qTip2/qTip2/commit/fd1f20a2f9bb9d840881e0084d27eb5c8c5cf304) - Fix calculateSize error that caused tips to have wrong dimensions
- [758d60c](http://github.com/qTip2/qTip2/commit/758d60c741319e7f7ba28bb7a7947c2fd94ed423) - Update README.md
- [bc11d6b](http://github.com/qTip2/qTip2/commit/bc11d6be4fee1f9cd8bdd9cea6afbf7fa92099c4) - Fix jQuery 1.9.1 issues in offset plugin.
- [b3adf94](http://github.com/qTip2/qTip2/commit/b3adf94e5be617df28594220995d6ef6a40149ef) - Fix incorrect positioning logic for CIRCLE type <area/> elements.
- [0775f5b](http://github.com/qTip2/qTip2/commit/0775f5b2ffe8008d1efc3b12e64710f9402c9a7c) - Accidentally left in some debugging code. Take it out
- [32391d4](http://github.com/qTip2/qTip2/commit/32391d49bad1e8b0ee439ae8801b8ee009338893) - Enforce yx-type where possible on position.my. Add much better Viewport handling to Imagemap and SVG plugins, making it possible to pass through proper height/widths for specific non-DOM elements whilst prevnting thre gular position.at adjustments. Further work to implement complex Imagemap-type positioning to SVG.
- [55238d1](http://github.com/qTip2/qTip2/commit/55238d120c5b8da4fe67011e9d690c1629e34a0d) - SVG plugin now supports complex shapes, just like Imagemap plugin, via use of generalized polys plugin used by both.
- [959b86b](http://github.com/qTip2/qTip2/commit/959b86b49c42317fc4afe83ec15812cb3b217889) - Ensure we parse content.title as a function first, before checking for deferreds
- [ce86648](http://github.com/qTip2/qTip2/commit/ce8664810ca7d651b652d3890b9822727e4c8e4f) - Remove AJAX plugin in favour of a deferred approach, with deprecated content.ajax->deferred converter
- [e9026a0](http://github.com/qTip2/qTip2/commit/e9026a074316db01cbcb2913796cbc64b3c981af) - Implement ajax.once compatibility in new Deferred casting. Remove AJAX plugin from Gruntfile
- [5c88d38](http://github.com/qTip2/qTip2/commit/5c88d38b941d1d33dc376709e5778936ccdfb747) - Move sanitization and createWidgetClass methods to intro.js
- [196ded1](http://github.com/qTip2/qTip2/commit/196ded15225ceb04740539f6ecef579651ce8c85) - Add checks durinf imagesLoaded wait to ensure tooltip doesn't 'stick' when mousing over the target element quickly
- [8ccba50](http://github.com/qTip2/qTip2/commit/8ccba50b6a95421ab9b3d2bee1d57198fb03d584) - Fix outerWidth.outerHeight calls, fixes [#497](http://github.com/qTip2/qTip2/issues/497). Also reeeemvoed undocumented api.get('dimensions') and api.get('offset') methods, and moved convertNotation to intro.js
- [14f20e8](http://github.com/qTip2/qTip2/commit/14f20e82a2229be2aaf455f26436a7e063fa0da2) - Fix small error in mouse storage causing an issue with distance hiding
- [13c9fbc](http://github.com/qTip2/qTip2/commit/13c9fbcd3cf497ce73075ff9da3b6ae1103973f0) - Ensure 'this' context is set for Deferred content.ajax conversion
- [2dc5061](http://github.com/qTip2/qTip2/commit/2dc506189e65a7ed383fadeddb7100c526da0ace) - Fix problem with sanitizeOptions
- [936d5d7](http://github.com/qTip2/qTip2/commit/936d5d702ed6813e2ec02d8783d04cdfc262dcb2) - Fixborder-radius issue on titlebar element. Fixes [#500](http://github.com/qTip2/qTip2/issues/500)
- [39c8d05](http://github.com/qTip2/qTip2/commit/39c8d05869a1dab3e59a2afda0edf128fbc82810) - Clean up option sanitization and globalize invalidOpt and invalidContent methods
- [4c2ac46](http://github.com/qTip2/qTip2/commit/4c2ac46e39d1875a63c3466fc7914ef2875ec479) - Fix destroy logic to ensure it doesn't error out within show/hide handlers. Use = null instead of delete
- [7ca6ee3](http://github.com/qTip2/qTip2/commit/7ca6ee38a863da2dc89fc2adc39edb159ca77dfd) - Restructing of core library
- [1ce2aa7](http://github.com/qTip2/qTip2/commit/1ce2aa754544c04f67ec71c7cd412c50f78f4bbb) - Fix some mouse positioning issues
- [37c6c1b](http://github.com/qTip2/qTip2/commit/37c6c1bc4dd08cdad00eb9e1cfa317130a95050b) - Dump to version 2.1
- [581224d](http://github.com/qTip2/qTip2/commit/581224de9fae6347f4e622d091ebb733c8c445ca) - Add triggering flag to fix destroy on hide bug. Also ensure we hide if calling destroy() when rendered
- [556396e](http://github.com/qTip2/qTip2/commit/556396e06b87a6dce1a81b1179c92ec22534057b) - Ensure process is only called once in destroy
- [3e667f3](http://github.com/qTip2/qTip2/commit/3e667f302e90b0a5bd6d28301663e9e92570fbb2) - Use delete instead of setting to null. Fixes [#505](http://github.com/qTip2/qTip2/issues/505)
- [8152102](http://github.com/qTip2/qTip2/commit/81521024ab6b470e8146303be2c03bd8caff5e14) - Remove console logs... woops.
- [a876606](http://github.com/qTip2/qTip2/commit/a876606bd57903acfa2be9d900808dfe27a5589c) - Ensure we cue ajax.success and ajax.error handlers before set in content.ajax converter to ensure compat with 2.0
- [3589915](http://github.com/qTip2/qTip2/commit/35899152aa02f530950e21aa002fe8c980ed2f1c) - Fix issue with content.text being ignored in content.ajax conversion
- [6d7e391](http://github.com/qTip2/qTip2/commit/6d7e39170ca06af7f2319debe28b8bf1532b0b1e) - Fix package.json file
- [abd9a1a](http://github.com/qTip2/qTip2/commit/abd9a1acda3ba51c94e3ec858ff1d7c099af7e50) - Fix event bindings
- [27a7da1](http://github.com/qTip2/qTip2/commit/27a7da178d4c46d8abd7527a59b274acbce04696) - Fix missing whitespace issue in event namespacing
- [0103d41](http://github.com/qTip2/qTip2/commit/0103d410189309621aa2d10fe4bf0db2eb6edcc5) - Tips improvements and fixes
- [036b0f8](http://github.com/qTip2/qTip2/commit/036b0f856bdb6c9b3acc16cc66a0cda5dbc478c6) - Further improvements and separation of files for better organisation.
- [f1f588f](http://github.com/qTip2/qTip2/commit/f1f588f849b24af5801a2dfc75fb35627053159f) - Initial tips.js conversion work
- [bd10787](http://github.com/qTip2/qTip2/commit/bd10787758a0899e8a1f83e406cb589e50e8e21a) - Tips plugin converted to new protype format
- [c87b668](http://github.com/qTip2/qTip2/commit/c87b66898612dc6f9703f4b0d722d97c7024accd) - Ensure content is set prior to ajax.once: false requests. Final fix [#513](http://github.com/qTip2/qTip2/issues/513)
- [cda2d90](http://github.com/qTip2/qTip2/commit/cda2d900d815c4854030808b048673bd5c36c6ee) - Add gitmodule check to gruntfile
- [8e06fe7](http://github.com/qTip2/qTip2/commit/8e06fe796a5977f2e1e87bb1e5437fa356bf3640) - Convert modal and ie6 plugins over to new prototype syntax
- [4acc8d0](http://github.com/qTip2/qTip2/commit/4acc8d0355088ffe09ae8fab6aeb164354f07a1b) - Use event delegation for common events handlers. Add new data-qtip-id attribute to target and tooltips. Remove data-hasqtip helper in favour of former improvement.
- [6e97407](http://github.com/qTip2/qTip2/commit/6e974070638afb628545b4d8d8b5eb063f241d9e) - Fix offste calculation problem when using overflow parent
- [6a2db0d](http://github.com/qTip2/qTip2/commit/6a2db0d0122e6ccb40e4ac9be739b0a61993f17f) - Fix [#519](http://github.com/qTip2/qTip2/issues/519) problem of deferred loading after $.ready. Also fix error in content load.
- [7c118c7](http://github.com/qTip2/qTip2/commit/7c118c7b315e43c6b082f82ed73076f81e91890d) - Fix loop issue in venorCSS causing issues in OldIE
- [cf5bc0d](http://github.com/qTip2/qTip2/commit/cf5bc0da5b13eb3f030ba670e611c96b66989740) - Put least expensive checks first
- [8e7d07f](http://github.com/qTip2/qTip2/commit/8e7d07faaa3d54b42dd85291ac7a2e87fb7e782c) - Merge pull request [#527](http://github.com/qTip2/qTip2/issues/527) from timtucker/patch-1
- [273f3d8](http://github.com/qTip2/qTip2/commit/273f3d8890766cf391786933e1973deceb491170) - Fix disabling
- [b14a748](http://github.com/qTip2/qTip2/commit/b14a748f198163184fa5b58987f3667f6e93893a) - Fix positioning binding
- [de8a799](http://github.com/qTip2/qTip2/commit/de8a7995126794e62091deaf447e2501aae497d9) - Take body offset into account when using mouse positioning
- [9485f43](http://github.com/qTip2/qTip2/commit/9485f43bf896cb5d19b43941da2e1bd363bc0aa5) - Added px to 10 value in qtip-tipsy qtip-titlebar and qtip-tipsy qtip-content padding
- [d146271](http://github.com/qTip2/qTip2/commit/d146271d3440dcc3e156f05832a2848bd2c38ad7) - Merge pull request [#531](http://github.com/qTip2/qTip2/issues/531) from eusonlito/master
- [78790c9](http://github.com/qTip2/qTip2/commit/78790c92569ed7e624dbf015bdf68f5d1c2bdb6e) - Add dist/ and node_modules/ to .gitignore
- [4fc6b06](http://github.com/qTip2/qTip2/commit/4fc6b06950125c15073c4b4a62904578a4d1b4f3) - Merge pull request [#537](http://github.com/qTip2/qTip2/issues/537) from ThiefMaster/patch-1
- [32227f1](http://github.com/qTip2/qTip2/commit/32227f15ad18ce5e073522efb7b4a76642ff0264) - Use detach() instead of remove. Fixes [#543](http://github.com/qTip2/qTip2/issues/543)
- [e688326](http://github.com/qTip2/qTip2/commit/e688326965c16385cdb2e93b210a1900f0cc28a3) - Remove imagesLoaded from the main file. Add it as dependancy and include it in dist instead.
- [09b5810](http://github.com/qTip2/qTip2/commit/09b5810f099a40d6d92a417b1af8caaaef500908) - Use bounding box for unknown SVG elements. Fixes [#547](http://github.com/qTip2/qTip2/issues/547)
- [ef3a37b](http://github.com/qTip2/qTip2/commit/ef3a37bc1ff77a0eea9556dd86f7969c3b018744) - Fix error in tips.js. Fixes [#545](http://github.com/qTip2/qTip2/issues/545)
- [ef9bd72](http://github.com/qTip2/qTip2/commit/ef9bd72e9ed12a929e0b34726cefa38466a99397) - Update Read me
- [21ba6b8](http://github.com/qTip2/qTip2/commit/21ba6b8b9594f624bd5e58791788cabcb8d5f54b) - Add bower package. Update JSON files in prep for 2.1.0
- [ccf84b9](http://github.com/qTip2/qTip2/commit/ccf84b93961a1b650e0beb4399a0cbc2dfa71af3) - Fix buggy cleanData override. Thanks marcbc
- [1b45e98](http://github.com/qTip2/qTip2/commit/1b45e985309599293cfd33b6c284ed0e15dc2a0c) - Always reposition after deferred has finished (especially for ajax). Fixes [#518](http://github.com/qTip2/qTip2/issues/518) displacement problem with images.
- [8df8d98](http://github.com/qTip2/qTip2/commit/8df8d985ce2403a220547fa0c6f0694598f7440f) - Add VML-specific adjustments to offset calculations for IE8/7/6. Fixes [#514](http://github.com/qTip2/qTip2/issues/514)