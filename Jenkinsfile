def evalValue(expression, path = null) {
    def output = sh( returnStdout: true, script: """
            mvn org.apache.maven.plugins:maven-help-plugin:3.5.1:evaluate \
                -Dexpression=${ expression } -q -DforceStdout \
                ${ path==null ? '' : ('-pl='+path) }
        """);
    def result = output.readLines().last();
    if (result.startsWith('[ERROR]'))
        error("[ERROR] Failed to get property » ${ expression } \n ${ output }")
    return result;
}

def getToolchainId(mod) {
	return 'toolchain-openjdk-1-8-0';
}

def installArtifact(mod, parent = null) {
	if(!mod.active()) {
		skipStage()
		return
	}
	def relPath = (parent == null ? '.' : mod.relPathFrom(parent))
	// get module metadata
	def groupId = mod.metadata().get('maven.groupId');
	def artifactId = mod.metadata().get('maven.artifactId');
	def version = mod.metadata().get('maven.version');
	def metadata = [ 'groupId': groupId, 'artifactId': artifactId, 'version': version ];
	echo "Building: ${ groupId }:${ artifactId }:${ version }"
	try {
		sh "mvn -P ${ REPOS },${ getToolchainId(mod) },ci-install -pl=${ relPath }"
	} finally {
		def baseName = "${ artifactId }-${ version }"
		// archive artifacts
		dir(path: "${ mod.path() }/target") {
			if(!fileExists("${ baseName }.pom")) {
				// create spec .pom in target/ path
				sh "cp -T '${ mod.path() }/pom.xml' '${ baseName }.pom'"
			}
			sh 'ls -l'
			archiveArtifacts artifacts: "${ baseName }.pom", fingerprint: true
			if(mod.hasTag('pack-jar')) {
				archiveArtifacts artifacts: "${ baseName }*.jar", fingerprint: true
			}
		}
		// create signatures
		signArtifacts(artifacts: "${ baseName }*")
		// bundle artifacts + signatures
		// # bundle pom: mark for git-tagging
		bundleArtifacts( bundle: mod.id(),
				artifacts: "${ baseName }.pom",
				metadata: metadata + [ 'git.tag': true, 'git.tag.prefix': mod.id() ]);
		// # bundle pom signature
		bundleArtifacts( bundle: mod.id(),
				artifacts: "${ baseName }.pom.*",
				metadata: metadata);
		// # bundle jar artifacts + signatures
		for (test in [ false, true ]) {
			for (classifier in [ '', 'javadoc', 'sources' ]) {
				if(test)
					classifier = classifier=='' ? 'tests' : ('test-'+classifier);
				bundleArtifacts( bundle: mod.id(),
						artifacts: "${ baseName }${ classifier=='' ? '' : ('-'+classifier) }.jar*",
						metadata: metadata + [ 'classifier': classifier ]);
			}
		}
	}
}

def testArtifacts(mods, tag, toolchainId, testProfile, parent = null, properties = []) {
	mods = mods.findAll({ it.hasTag(tag) })
	stage(tag) {
		if(mods.isEmpty()) {
			skipStage()
			return
		}
		def modPaths = mods.collect({ it.relPathFrom(parent) }).join(',');
		def props = properties.collect({ "-D${ it }" }).join(' ');
		sh "mvn -P ${ REPOS },${ toolchainId },ci-test-build -pl=${ modPaths } ${ props }"
		sh "mvn --fail-never -P ${ REPOS },${ toolchainId },ci-test-exec,${ testProfile } -pl=${ modPaths } ${ props }"
		// check tests, archive reports in case junit flags errors
		junit '*/target/surefire-reports/*.xml'
		if(currentBuild.resultIsWorseOrEqualTo('UNSTABLE')) {
			archiveArtifacts artifacts: '*/target/surefire-reports/*.xml'
		}
		// clean up the test reports
		sh 'rm -R */target/surefire-reports/*'
	}
}

stage('Init Context') {
	if(env.BRANCH_NAME == 'master') {
		env.REPOS = 'repo-releases'
	} else {
		env.REPOS = 'repo-releases,repo-development'
	}
}

bundleContext {
	node( label: 'linux && java-8' ) {
		stage('Checkout SCM') {
			checkout(scm)
			sh 'echo "-s=.mvn/settings.xml" >> .mvn/maven.config'
			// TODO actually place the global-toolchains file on all jenkins hosts!
			sh 'echo "--global-toolchains=.mvn/toolchains.xml" >> .mvn/maven.config'
		}

		//sh 'chmod +x $WORKSPACE/.build/*'
		//env.setProperty('PATH+SCRIPTS', "${ env.WORKSPACE }/.build")

		withModules {
			repoProxy(['maven>central': 'central', 'maven>development': 'rnet-development']) {
				stage('Init Project') {
					// future init will auto discover modules with maven -> proxy required

					addModule( id: 'maven-jenkins-workflow',  path: '.',  name: 'Maven Jenkins Workflow',  tags: [ 'pack-jar', 'jdk-1.8.0' ] )
				}
				def parentMod = getModule(id: 'maven-jenkins-workflow');

				stage('Init Modules') {
					perModule(failFast: true) {
						def mod = getModule();
						def relPath = mod.relPathFrom(parentMod);
						mod.metadata().put('maven.groupId', evalValue('project.groupId', relPath));
						mod.metadata().put('maven.artifactId', evalValue('project.artifactId', relPath));
						def version = evalValue('project.version', relPath);
						mod.metadata().put('maven.version', version);
						// check skip flag
						// if not skipped -> check if this version already exists!
						mod.activate(!mod.hasTag('skip') && !gitTagExists2(scm: scm, tag: "${ mod.id() }/v${ version }"));
					}
				}
				stage ('Info') {
					sh 'printenv | sort'
				}

				stage('Update Maven Repo') {
					echo 'purging local maven repository'
					sh "mvn -P ${ REPOS } dependency:purge-local-repository -DactTransitively=false -DreResolve=false"

					echo 'caching validation dependencies'
					sh "mvn -P ${ REPOS },ci-validate dependency:resolve-plugins dependency:resolve -U --fail-never"

					if(checkAllModules(match: 'all', active: false)) {
						echo 'skipping build dependency download » unused'
					} else {
						echo 'caching build dependencies'
						sh "mvn -P ${ REPOS },ci-install dependency:resolve -U --fail-never"
					}
				}

				stage('Install Workflow Plugin') {
					installArtifact( getModule(id: 'maven-jenkins-workflow') );
				}

				stage('Code Validation') {
					// note: bugged maven artifact resolve requires all modules to be locally installed before license verification
					sh "mvn -P ${ REPOS },ci-validate --fail-at-end -T1C"
				}

				stage('Smoke Test') {
					def mods = getModules(withTags: [ 'test-smoke' ]);
					if(!mods.any({ it.active() })) {
						skipStage()
						return
					}

					testArtifacts(mods, 'jdk-1.8.0', 'toolchain-openjdk-1-8-0', 'test-smoke');
				}
			}

			stage('Log Build Result') {
				perModule {
					def mod = getModule();
					if(!mod.active()) {
						skipStage()
						return
					}
					// bundle info
					bundleInfo( bundle: mod.id(), metadata: true )
					// merge bundles into default
					bundleMerge( source: mod.id() )
				}
			}
		}

		stage('Clean Workspace') {
			cleanWs()
		}
	}

	stage('Deploy') {
		deployArtifacts( pipe: 'maven>publish' )
	}
}
