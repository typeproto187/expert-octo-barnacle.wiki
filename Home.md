<div id="repo-content-pjax-container" class="repository-content ">

    
      
  <div id="wiki-wrapper" class="page">
    <div class="d-flex flex-column flex-md-row gh-header">
      <h1 class="flex-auto min-width-0 mb-2 mb-md-0 mr-0 mr-md-2 gh-header-title">Building from source</h1>

        <div class="mt-0 mt-lg-1 flex-shrink-0 gh-header-actions">
          <a href="#wiki-pages-box" class="d-md-none ">Jump to bottom</a>

        </div>
    </div>

    <div class="mt-2 mt-md-1 pb-3 gh-header-meta">
      Ásgeir Örn Loftsson edited this page <relative-time datetime="2019-11-29T19:38:34Z" class="no-wrap" title="Nov 29, 2019, 1:38 PM CST">on Nov 29, 2019</relative-time>
      ·
      <a href="/furrtek/portapack-havoc/wiki/Building-from-source/_history" class="muted-link">
        16 revisions
      </a>
    </div>

  <div id="wiki-content" class="mt-4">
    <div class="gutter-condensed gutter-lg flex-column flex-md-row d-flex">

  <div class="flex-shrink-0 col-12 col-md-9 mb-4 mb-md-0">
            <div id="wiki-body" class="gollum-markdown-content">
            <div class="markdown-body">
              <p>Required:</p>
<ul>
<li>Ubuntu Xenial (16.04.1)</li>
<li>The latest version of <a href="https://developer.arm.com/open-source/gnu-toolchain/gnu-rm" rel="nofollow">GCC-ARM-Embedded</a>
</li>
<li><a href="https://cmake.org/download/" rel="nofollow">CMake 2.8.9 or newer</a></li>
<li><a href="http://dfu-util.sourceforge.net" rel="nofollow">dfu-util 0.7 or 0.8</a></li>
</ul>
<hr>
<p>For Arch Linux :
Install the package <a href="http://aur.archlinux.org/packages/gcc-arm-none-eabi-bin" rel="nofollow">gcc-arm-none-eabi-bin</a> from the AUR.</p>
<p>Then, install the other requirements if needed:</p>
<pre><code>sudo pacman -S dfu-util
sudo pacman -S cmake
sudo pacman -S git
$ wget https://bootstrap.pypa.io/get-pip.py
$ sudo python2.7 get-pip.py

sudo pip install pyyaml

</code></pre>
<hr>
<p>For Ubuntu x86 or x86_64:</p>
<p><strong>This process is for cross compiling on an x86 platform and does not work on an Arm platform such as raspberry pi.</strong></p>
<p><strong>NOTE: The PPA version of gcc-arm-embedded is no longer supported or available on Launchpad. The project has been migrated to <a href="https://developer.arm.com/open-source/gnu-toolchain/gnu-rm" rel="nofollow">Arm's website</a>. The PPA install section has been replaced with the manual install version below.</strong></p>
<p><strong>It is necessary to use the latest version of GCC-ARM</strong> (version 6.3.1 20170620 and version 9 2019q4 are known to work).</p>
<p>To install the arm.com version:</p>
<ul>
<li>Download the <a href="https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads" rel="nofollow">latest release</a> of gcc-arm-none-eabi and place in /opt. Check the <a href="https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads" rel="nofollow">latest release</a> link for the URL if using wget from the CLI.</li>
</ul>
<pre><code>cd /opt
sudo wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/9-2019q4/RC2.1/gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2
</code></pre>
<ul>
<li>Unpack the tarball to the same directory</li>
</ul>
<pre><code>sudo tar xjf gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2
</code></pre>
<ul>
<li>Do one of the following: Temporarily add compiler to path, Permanently add compiler to path, or edit the porta-pack toolchain-arm-cortex-m.cmake file</li>
</ul>
<p>Temporarily add compiler to path (needs to be done every time you open a new terminal)</p>
<pre><code>export PATH=$PATH:/opt/gcc-arm-none-eabi-9-2019-q4-major/bin
</code></pre>
<p>Permanently add compiler to path (only need to do once but may make path variable too long or slow down the system a little)</p>
<pre><code>sudo nano /etc/environment

...
PATH="{existing path string}:/opt/gcc-arm-none-eabi-9-2019-q4-major/bin"
...
</code></pre>
<p>Edit the {porta-pack_source_folder}/firmware/toolchain-arm-cortex-m.cmake file (needs to be done each time you download the portapack source). You must wait to run this command until after you clone the git repository later in the install steps.</p>
<pre><code>sed -i -e 's:arm-none-eabi-g:/opt/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-g:g' firmware/toolchain-arm-cortex-m.cmake
</code></pre>
<p>Replace "arm-none-eabi-gcc" in the <code>CMAKE_FORCE_C_COMPILER</code> and <code>CMAKE_C_COMPILER</code> lines by the full path to the up-to-date version of gcc installed in the previous step. Do the same for "arm-none-eabi-g++" in the <code>CMAKE_FORCE_CXX_COMPILER</code> and <code>CMAKE_CXX_COMPILER</code> lines.</p>
<p>The beginning of the file should look like this:</p>
<pre><code>if(CMAKE_VERSION VERSION_LESS 3.6)
  include(CMakeForceCompiler)
  CMAKE_FORCE_C_COMPILER(/opt/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-gcc GNU)
  CMAKE_FORCE_CXX_COMPILER(/opt/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-g++ GNU)
else()
  set(CMAKE_C_COMPILER /opt/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-gcc)
  set(CMAKE_CXX_COMPILER /opt/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-g++)
  set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
endif()
</code></pre>
<ul>
<li>Then, install the other requirements if needed:</li>
</ul>
<pre><code>sudo apt install python
sudo apt install python2.7
sudo apt install dfu-util
sudo apt install cmake
sudo apt install git
$ wget https://bootstrap.pypa.io/get-pip.py
$ sudo python2.7 get-pip.py

sudo pip install pyyaml
sudo pip install image  (for building world map with adsb_map.py later)






</code></pre>
<p>NOTE: the command 'python' should point to python2.7. You can check with</p>
<pre><code>python --version
</code></pre>
<hr>
<p>Clone the repository and let gcc do the work:</p>
<pre><code>git clone https://github.com/furrtek/portapack-havoc.git
cd portapack-havoc
git submodule update --init --recursive
</code></pre>
<p>If you didn't add gcc-arm-embedded compiler to the path (outlined above), then edit toolchain-arm-cortex-m.cmake file now to use the complete path to the compiler.</p>
<pre><code>sed -i -e 's:arm-none-eabi-g:/opt/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-g:g' firmware/toolchain-arm-cortex-m.cmake
</code></pre>
<pre><code>mkdir build
cd build
cmake ..
make firmware
</code></pre>
<p>Give it some time and you should end up with a fresh /firmware/portapack-h1-havoc.bin file. You can now <a class="internal present" href="/furrtek/portapack-havoc/wiki/Flashing">flash it</a>.</p>

            </div>

            <div id="wiki-footer" class="mt-5 mb-0 wiki-footer gollum-markdown-content">
              <div class="Box Box--condensed bg-gray box-shadow">
                <div class="Box-body  markdown-body">
                  <p><em><strong>### _large</strong></em></p>

                </div>
              </div>
            </div>
        </div>

</div>
    <div class="flex-shrink-0 col-12 col-md-3">
              <div class="wiki-rightbar">
          <div id="wiki-pages-box" class="mb-4 wiki-pages-box js-wiki-pages-box" role="navigation">
            
<div class="Box Box--condensed box-shadow">
  <div class="Box-header js-wiki-toggle-collapse" style="cursor: pointer">
    <h3 class="Box-title">
      <svg class="octicon octicon-triangle-down js-wiki-sidebar-toggle-display d-none" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="M4.427 7.427l3.396 3.396a.25.25 0 00.354 0l3.396-3.396A.25.25 0 0011.396 7H4.604a.25.25 0 00-.177.427z"></path></svg>
      <svg class="octicon octicon-triangle-right js-wiki-sidebar-toggle-display" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="M6.427 4.427l3.396 3.396a.25.25 0 010 .354l-3.396 3.396A.25.25 0 016 11.396V4.604a.25.25 0 01.427-.177z"></path></svg>
      Pages <span title="23" class="Counter Counter--gray ">23</span>
    </h3>
  </div>
  <div class="d-none js-wiki-sidebar-toggle-display">
    <div class="filter-bar">
      <input type="text" id="wiki-pages-filter" class="form-control input-sm input-block js-filterable-field" placeholder="Find a Page…" aria-label="Find a Page…" autocomplete="off">
    </div>

    <ul class="m-0 p-0 list-style-none" data-filterable-for="wiki-pages-filter" data-filterable-type="substring" data-pjax="">
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki">Home</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/ADS-B-receiver">ADS B receiver</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/ADS-B-transmitter">ADS B transmitter</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Analog-audio-receiver">Analog audio receiver</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Building-from-source">Building from source</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Capture">Capture</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Close-Call">Close Call</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Custom-remote">Custom remote</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Flashing">Flashing</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Frequency-manager">Frequency manager</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/LCR-transmitter">LCR transmitter</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/LGE-tool">LGE tool</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Microphone-transmitter">Microphone transmitter</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Play-Dead-mode">Play Dead mode</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/POCSAG-receiver">POCSAG receiver</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/PWM-RSSI-output">PWM RSSI output</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/RDS-transmitter">RDS transmitter</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Screenshot">Screenshot</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Sleep">Sleep</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Soundboard">Soundboard</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Stealth-mode">Stealth mode</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/TPMS">TPMS</a></strong>
        </li>
        <li class="Box-row wiki-more-pages">
          <strong><a class="d-block" href="/furrtek/portapack-havoc/wiki/Unistroke-text-entry">Unistroke text entry</a></strong>
        </li>
        <li class="Box-row wiki-more-pages-link">
          <button type="button" class="f6 mx-auto btn-link muted-link js-wiki-more-pages-link">
            Show 8 more pages…
          </button>
        </li>
    </ul>
  </div>
</div>

          </div>

            <div class="gollum-markdown-content">
              <div class="Box Box--condensed mb-4">
                <div class="Box-body wiki-custom-sidebar markdown-body">
                  <p>Receivers</p>
<ul>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/ACARS-receiver">ACARS receiver</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/ADS-B-receiver">ADS-B receiver</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/AFSK">AFSK</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/AIS">AIS</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Analog-audio-receiver">Analog audio receiver</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Analog-TV">Analog TV</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/APRS">APRS</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/BTLE">BTLE</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Capture">Capture</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Close-Call">Close Call</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/ERT-Meter">ERT Meter</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/LoRa">LoRa</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/NRF">NRF</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/POCSAG-receiver">POCSAG receiver</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Radiosonde-receiver">Radiosonde receiver</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/SIGFOX">SIGFOX</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/SSTV">SSTV</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/TPMS">TPMS</a></li>
</ul>
<p>Transmitters</p>
<ul>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/ADS-B-transmitter">ADS-B transmitter</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/APRS">APRS</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Burger-pagers">Burger pagers</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Custom-remote">Custom remote</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Frequency-manager">Frequency manager</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Jammer">Jammer</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Key-fob">Key fob</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/LCR-transmitter">LCR transmitter</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/LGE-tool">LGE tool</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Microphone-transmitter">Microphone transmitter</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Morse-transmitter">Morse transmitter</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/OOK-encoders">OOK encoders</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/RDS-transmitter">RDS transmitter</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/POCSAG-transmitter">POCSAG transmitter</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Signal-generator">Signal generator</a></li>
<li><a class="internal present" href="/furrtek/portapack-havoc/wiki/Soundboard">Soundboard</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/SSTV">SSTV</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/TEDI-LCR-AFSK">TEDI/LCR AFSK</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/TouchTunes-remote">TouchTunes remote</a></li>
<li><a class="internal absent" href="/furrtek/portapack-havoc/wiki/Xy-Ep-transmitter">Xy/Ep transmitter</a></li>
</ul>

                </div>
              </div>
            </div>

          <h5 class="mt-0 mb-2">Clone this wiki locally</h5>
          <div class="width-full input-group">
            <input id="wiki-clone-url" type="text" data-autoselect="" class="form-control input-sm text-small text-gray input-monospace" aria-label="Clone URL for this wiki" value="https://github.com/furrtek/portapack-havoc.wiki.git" readonly="">
            <span class="input-group-button">
              <clipboard-copy for="wiki-clone-url" aria-label="Copy to clipboard" class="btn btn-sm zeroclipboard-button" tabindex="0" role="button">
                <svg class="octicon octicon-clippy" height="16" viewBox="0 0 16 16" version="1.1" width="16" aria-hidden="true"><path fill-rule="evenodd" d="M5.75 1a.75.75 0 00-.75.75v3c0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75v-3a.75.75 0 00-.75-.75h-4.5zm.75 3V2.5h3V4h-3zm-2.874-.467a.75.75 0 00-.752-1.298A1.75 1.75 0 002 3.75v9.5c0 .966.784 1.75 1.75 1.75h8.5A1.75 1.75 0 0014 13.25v-9.5a1.75 1.75 0 00-.874-1.515.75.75 0 10-.752 1.298.25.25 0 01.126.217v9.5a.25.25 0 01-.25.25h-8.5a.25.25 0 01-.25-.25v-9.5a.25.25 0 01.126-.217z"></path></svg>
              </clipboard-copy>
            </span>
          </div>
        </div>

</div></div>  </div>


  </div>
</div>