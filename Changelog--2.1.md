# <font>Change log</font>

<a name="2.2.0"></a>
## 2.2.0

### Summary

<a name="2.2.0-imagesloaded"></a>
### [imagesLoaded](https://github.com/desandro/imagesloaded) dependency
2.2 removed the [imagesLoaded](https://github.com/desandro/imagesloaded) library from the main `jquery.qtip.js` file in favour of a separate include, to allow for easier use with RequireJS and other AMD loaders.

If you were previously relying on the imagesLoaded plugin for proper positioning of tooltips with images within them, please make sure to include the `imagesLoaded.pkg.min.js` on your site **after** qTip2.

<a name="2.2.0-modal-backdrop"></a>
### Modal backdrop now uses `position: fixed` and `100%` dimensions 
Starting with 2.2, the `Modal` plugin no longer uses dynamically updated `position: absolute` and `top`/`left` CSS attributes, and instead uses a `position: fixed` approach. The IE6 plugin has been updated to reflect this fact and compensate where needed.

<a name="2.2.0-tip-asymmetrical"></a>
- Asymmetrical tip dimensions fixed (#558)
`2.1.0` introduced a rendering issue with tips which had a wider width than height. This is now fixed in `v2.2.0`



### Commit history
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

<a name="2.1.1-bugs"></a>
- Fix negative tip offset on 'center' positions (#556).
- Fix error when using both title and position (#511).
- **Fix bower.json** - Fixes `bower install qtip2` command (#550).

<a name="2.1.0"></a>
## 2.1.0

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