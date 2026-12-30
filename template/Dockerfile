# ---------------------------------------------------------------------------
# See the NOTICE file distributed with this work for additional
# information regarding copyright ownership.
#
# This is free software; you can redistribute it and/or modify it
# under the terms of the GNU Lesser General Public License as
# published by the Free Software Foundation; either version 2.1 of
# the License, or (at your option) any later version.
#
# This software is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
# Lesser General Public License for more details.
#
# You should have received a copy of the GNU Lesser General Public
# License along with this software; if not, write to the Free
# Software Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA
# 02110-1301 USA, or see the FSF site: http://www.fsf.org.
# ---------------------------------------------------------------------------
FROM tomcat:${tomcatImageTag.tomcatVersion}-jre${tomcatImageTag.javaVersion}

#    ____  ____  ____      ____  _   __        _
#   |_  _||_  _||_  _|    |_  _|(_) [  |  _   (_)
#     \\ \\  / /    \\ \\  /\\  / /  __   | | / ]  __
#      > `' <      \\ \\/  \\/ /  [  |  | '' <  [  |
#    _/ /'`\\ \\_     \\  /\\  /    | |  | |`\\ \\  | |
#   |____||____|     \\/  \\/    [___][__|  \\_][___]

LABEL org.opencontainers.image.authors='XWiki Development Team <committers@xwiki.org>'
LABEL org.opencontainers.image.url='https://hub.docker.com/_/xwiki'
LABEL org.opencontainers.image.documentation='https://hub.docker.com/_/xwiki'
LABEL org.opencontainers.image.source='https://github.com/xwiki/xwiki-docker.git'
LABEL org.opencontainers.image.vendor='xwiki.org'
LABEL org.opencontainers.image.licenses='LGPL-2.1'

# Note: when using docker-compose, the ENV values below are overridden from the .env file.

# Install the command-line tools and the native libraries required at runtime. LibreOffice itself is not installed here
# (see the dedicated step below) but the libraries it dynamically links to (and which its deb packages don't declare)
# are installed here so that they come from the base image's own distribution release.
# Note that procps is required to get ps which is used by JODConverter to start LibreOffice.
# Note that libxinerama1, libdbus-glib-1-2, libcairo2, libcups2, libsm6, libx11-xcb1, libnss3, libxml2 and libxslt1.1
# are runtime dependencies of LibreOffice that are not pulled in transitively by its deb packages (this is the same set
# used by the XWiki Docker-based test framework that installs LibreOffice the same way).
# Note that libxtst6 and libxi6 are needed by the JDK's non-headless AWT backend (libawt_xawt.so), which the JVM loads
# when java.awt.headless is false, e.g. to let Java parse images (Tika/ImageIO indexing attachments in Solr). That
# library hard-links libXtst.so.6 and libXi.so.6, and with --no-install-recommends they are not pulled in transitively,
# so loading it fails with "libXtst.so.6: cannot open shared object file" (UnsatisfiedLinkError), cascading into
# "NoClassDefFoundError: Could not initialize class javax.imageio.ImageIO". In a container java.awt.headless defaults to
# true (no DISPLAY is set), so by default the JVM uses the headless backend (libawt_headless.so, no X11 deps) and the
# problem does not appear; installing these libraries keeps image parsing working when a user forces non-headless mode
# via -Djava.awt.headless=false or by setting a DISPLAY variable.
RUN set -eux; \\
  apt-get update; \\
  apt-get --no-install-recommends -y install \\
    curl \\
    unzip \\
    procps \\
    libxtst6 \\
    libxi6 \\
    libxinerama1 \\
    libdbus-glib-1-2 \\
    libcairo2 \\
    libcups2 \\
    libsm6 \\
    libx11-xcb1 \\
    libnss3 \\
    libxml2-dev \\
    libxslt1.1; \\
  rm -rf /var/lib/apt/lists/*

# Options for the downloads below. They fetch large archives (the XWiki WAR and the LibreOffice one weigh a few hundred
# megabytes each) from servers that occasionally reset the connection or slow down to a crawl, and without retries the
# first such hiccup aborts the whole build. Retrying does not weaken anything: every download is followed by a sha256
# verification, which is what guarantees we got the expected bytes. --retry-all-errors is needed on top of --retry
# because the failures seen in practice are mid-transfer ones (a reset connection, an HTTP/2 stream cancelled by the
# server), which --retry alone does not consider retryable.
ENV CURL_OPTIONS="-fSL --retry 5 --retry-all-errors --retry-delay 5 --connect-timeout 30"

# Install a controlled version of LibreOffice (the one XWiki supports and tests against, i.e. the LTS version) instead
# of the version shipped by the base image's own distribution release, so that it doesn't drift from the tested
# version. We take it from the Document Foundation download site (the same source and version used by the XWiki
# Docker-based test framework) and verify its sha256. Since the official image is built for both amd64 and arm64, we
# select the download matching the architecture and its sha256. The architecture is read from the image itself with
# dpkg --print-architecture rather than from Docker's TARGETARCH build argument, because TARGETARCH is only set
# automatically by BuildKit and the Docker Official Images infrastructure builds with the classic builder, where it
# would expand to the empty string. We install into /opt and symlink /opt/libreoffice, which is one of the paths XWiki
# (through JODConverter) probes to locate the LibreOffice installation automatically, so no extra configuration is
# needed. The deb packages install into /opt/libreoffice<major>.<minor>, so the symlink target is derived from
# LIBREOFFICE_VERSION by stripping its patch component rather than by globbing /opt. The -n flag of ln is what makes it
# replace /opt/libreoffice itself: without it, ln dereferences an already-existing symlink to a directory and creates
# the new link inside that directory instead. We then check that the symlink resolves to an actual soffice binary:
# since it is the only thing making JODConverter find LibreOffice, an installation landing elsewhere must fail the
# build rather than produce an image where office import/export silently doesn't work.
#
# The download site redirects each request to one of its mirrors, and some mirrors are broken (bad TLS chain, wrong
# file). curl's own retries request a new redirect each time, but don't cover a file whose sha256 doesn't match. Thus
# we retry the download and its verification together, up to 5 times, which also gives more chances to get a healthy
# mirror.
ENV LIBREOFFICE_VERSION="$libreofficeVersion"
ENV LIBREOFFICE_SHA256_AMD64="$libreofficeSha256Amd64"
ENV LIBREOFFICE_SHA256_ARM64="$libreofficeSha256Arm64"
ENV LIBREOFFICE_URL_PREFIX="https://download.documentfoundation.org/libreoffice/stable/\${LIBREOFFICE_VERSION}/deb"
RUN set -eux; \\
  LO_ARCH="\$(dpkg --print-architecture)"; \\
  case "\$LO_ARCH" in \\
    amd64) LO_ARCH_DIR=x86_64; LO_ARCH_FILE=x86-64; LO_SHA256=\$LIBREOFFICE_SHA256_AMD64 ;; \\
    arm64) LO_ARCH_DIR=aarch64; LO_ARCH_FILE=aarch64; LO_SHA256=\$LIBREOFFICE_SHA256_ARM64 ;; \\
    *) echo "Unsupported architecture [\$LO_ARCH] for the LibreOffice installation" >&2; exit 1 ;; \\
  esac; \\
  LO_ARCHIVE="LibreOffice_\${LIBREOFFICE_VERSION}_Linux_\${LO_ARCH_FILE}_deb.tar.gz"; \\
  for attempt in 1 2 3 4 5; do \\
    if curl \$CURL_OPTIONS "\${LIBREOFFICE_URL_PREFIX}/\${LO_ARCH_DIR}/\${LO_ARCHIVE}" -o /tmp/libreoffice.tar.gz \\
      && echo "\$LO_SHA256 */tmp/libreoffice.tar.gz" | sha256sum --strict -c -; then \\
      break; \\
    fi; \\
    rm -f /tmp/libreoffice.tar.gz; \\
    if [ "\$attempt" -eq 5 ]; then echo "Failed to download LibreOffice after 5 attempts" >&2; exit 1; fi; \\
    sleep 5; \\
  done; \\
  mkdir -p /tmp/libreoffice; \\
  tar -C /tmp/libreoffice -xf /tmp/libreoffice.tar.gz; \\
  dpkg -i /tmp/libreoffice/LibreOffice_\${LIBREOFFICE_VERSION}*_Linux_*_deb/DEBS/*.deb; \\
  ln -fns "/opt/libreoffice\${LIBREOFFICE_VERSION%.*}" /opt/libreoffice; \\
  test -x /opt/libreoffice/program/soffice; \\
  rm -rf /tmp/libreoffice /tmp/libreoffice.tar.gz

# Install XWiki as the ROOT webapp context in Tomcat
# Create the Tomcat temporary directory
# Configure the XWiki permanent directory
ENV XWIKI_VERSION="$xwikiVersion"
ENV XWIKI_URL_PREFIX "https://maven.xwiki.org/releases/org/xwiki/platform/xwiki-platform-distribution-war/\${XWIKI_VERSION}"
ENV XWIKI_DOWNLOAD_SHA256 $xwikiSha256
RUN set -eux; \\
  rm -rf /usr/local/tomcat/webapps/*; \\
  mkdir -p /usr/local/tomcat/temp; \\
  mkdir -p /usr/local/xwiki/data; \\
  curl \$CURL_OPTIONS "\${XWIKI_URL_PREFIX}/xwiki-platform-distribution-war-\${XWIKI_VERSION}.war" -o xwiki.war; \\
  echo "\$XWIKI_DOWNLOAD_SHA256 *xwiki.war" | sha256sum --strict -c -; \\
  unzip -d /usr/local/tomcat/webapps/ROOT xwiki.war; \\
  rm -f xwiki.war

# Copy the JDBC driver in the XWiki webapp
<%
println "# We take the database driver version from the Maven Central repository since we want to control the version "
println "# used and have it being consistent with what is tested in the CI."
if (db == 'mysql') {
  println "ENV MYSQL_JDBC_VERSION=\"$mysqlJDBCVersion\""
  println "ENV MYSQL_JDBC_SHA256=\"$mysqlJDBCSha256\""
  println "ENV MYSQL_JDBC_PREFIX=\"https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/\${MYSQL_JDBC_VERSION}\""
  println "ENV MYSQL_JDBC_ARTIFACT=\"mysql-connector-j-\${MYSQL_JDBC_VERSION}.jar\""
  println "ENV MYSQL_JDBC_TARGET=\"/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/\${MYSQL_JDBC_ARTIFACT}\""
  println "RUN set -eux; \\"
  println "  curl \$CURL_OPTIONS \"\${MYSQL_JDBC_PREFIX}/\${MYSQL_JDBC_ARTIFACT}\" -o \$MYSQL_JDBC_TARGET; \\"
  print "  echo \"\$MYSQL_JDBC_SHA256 *\$MYSQL_JDBC_TARGET\" | sha256sum --strict -c -"
} else if (db == 'mariadb') {
  println "ENV MARIADB_JDBC_VERSION=\"$mariadbJDBCVersion\""
  println "ENV MARIADB_JDBC_SHA256=\"$mariadbJDBCSha256\""
  println "ENV MARIADB_JDBC_PREFIX=\"https://repo1.maven.org/maven2/org/mariadb/jdbc/mariadb-java-client/\${MARIADB_JDBC_VERSION}\""
  println "ENV MARIADB_JDBC_ARTIFACT=\"mariadb-java-client-\${MARIADB_JDBC_VERSION}.jar\""
  println "ENV MARIADB_JDBC_TARGET=\"/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/\${MARIADB_JDBC_ARTIFACT}\""
  println "RUN set -eux; \\"
  println "  curl \$CURL_OPTIONS \"\${MARIADB_JDBC_PREFIX}/\${MARIADB_JDBC_ARTIFACT}\" -o \$MARIADB_JDBC_TARGET; \\"
  print "  echo \"\$MARIADB_JDBC_SHA256 *\$MARIADB_JDBC_TARGET\" | sha256sum --strict -c -"
} else if (db == 'postgres') {
  println "ENV POSTGRES_JDBC_VERSION=\"$postgresJDBCVersion\""
  println "ENV POSTGRES_JDBC_SHA256=\"$postgresJDBCSha256\""
  println "ENV POSTGRES_JDBC_PREFIX=\"https://repo1.maven.org/maven2/org/postgresql/postgresql/\${POSTGRES_JDBC_VERSION}\""
  println "ENV POSTGRES_JDBC_ARTIFACT=\"postgresql-\${POSTGRES_JDBC_VERSION}.jar\""
  println "ENV POSTGRES_JDBC_TARGET=\"/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/\${POSTGRES_JDBC_ARTIFACT}\""
  println "RUN set -eux; \\"
  println "  curl \$CURL_OPTIONS \"\${POSTGRES_JDBC_PREFIX}/\${POSTGRES_JDBC_ARTIFACT}\" " +
    "-o \$POSTGRES_JDBC_TARGET; \\"
  print "  echo \"\$POSTGRES_JDBC_SHA256 *\$POSTGRES_JDBC_TARGET\" | sha256sum --strict -c -"
} %>

# Configure Tomcat. For example set the memory for the Tomcat JVM since the default value is too small for XWiki
COPY tomcat/setenv.sh /usr/local/tomcat/bin/

# Setup the XWiki Hibernate configuration
COPY xwiki/hibernate.cfg.xml /usr/local/tomcat/webapps/ROOT/WEB-INF/hibernate.cfg.xml

# Augment the XWiki WAR's own logback configuration with a rolling file appender so that logs are written both to the
# console (for "docker logs") and to a rotating file in the permanent directory, where they persist across container
# recreations. We patch the WAR's own file (rather than shipping a full copy of it) so that we don't drift from the
# version-specific logger levels it defines: the appender definition is inserted right after the opening
# <configuration> tag and its reference right after the existing "stdout" one.
COPY xwiki/logback-filelog-appender.xml xwiki/logback-filelog-ref.xml /tmp/
RUN set -eux; \\
  LOGBACK=/usr/local/tomcat/webapps/ROOT/WEB-INF/classes/logback.xml; \\
  sed -e \'/<configuration/r /tmp/logback-filelog-appender.xml\' \\
      -e \'/ref="stdout"/r /tmp/logback-filelog-ref.xml\' \\
      "\$LOGBACK" > "\$LOGBACK.new"; \\
  mv "\$LOGBACK.new" "\$LOGBACK"; \\
  rm -f /tmp/logback-filelog-appender.xml /tmp/logback-filelog-ref.xml

# Set a specific distribution id in XWiki for this docker packaging.
RUN sed -i \'s/<id>org.xwiki.platform:xwiki-platform-distribution-war</<id>org.xwiki.platform:xwiki-platform-distribution-docker</\' \\
  /usr/local/tomcat/webapps/ROOT/META-INF/extension.xed

# Add scripts required to make changes to XWiki configuration files at execution time
# Note: we don't run CHMOD since 1) it's not required since the executabe bit is already set in git and 2) running
# CHMOD after a COPY will sometimes fail, depending on different host-specific factors (especially on AUFS).
COPY xwiki/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh

# Make the XWiki directory (the permanent directory is included in it) persist on the host (so that it's not recreated
# across runs)
VOLUME /usr/local/xwiki

# At this point the image is done and what remains below are the runtime configuration used by the user to configure
# the container that will be created out of the image. Namely the user can override some environment variables with
#   docker run -e "var1=val1" -e "var2=val2" ...
# The supported environment variables that can be overridden are:
# - DB_USER: the name of the user configured for XWiki in the DB. Default is "xwiki". This is used to configure
#            xwiki's hibernate.cfg.xml file.
# - DB_PASSWORD: the password for the user configured for XWiki in the DB. Default is "xwiki". This is used to
#                configure xwiki's hibernate.cfg.xml file.
# - DB_DATABASE: the name of the database to use. Default is "xwiki". This is used to configure xwiki's
#                hibernate.cfg.xml file.
# - DB_HOST: The name of the host (or docker container) containing the database. Default is "db". This is used to
#            configure xwiki's hibernate.cfg.xml file.
# - DB_PORT: The port on which the database listens. When not set, the JDBC driver's default port is used
#            (<%= (db == 'postgres') ? '5432' : '3306' %>). This is used to configure xwiki's hibernate.cfg.xml file.
# - CONTEXT_PATH: The name of the context path under which XWiki will be deployed in Tomcat. If not specified then it'll
#                 be deployed as ROOT.
# - JDBC_PARAMS: Replaces the default JDBC parameters with the passed ones.

# Example:
#   docker run -it -e "DB_USER=xwiki" -e "DB_PASSWORD=xwiki" <imagename>

# Starts XWiki by starting Tomcat. All options passed to "docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]"
# are also passed to docker-entrypoint.sh. If "xwiki" is passed then XWiki will be configured the first time the
# container executes and Tomcat will be started. If some other parameter is passed then it'll be executed to comply
# with best practices defined at https://github.com/docker-library/official-images#consistency.
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["xwiki"]
