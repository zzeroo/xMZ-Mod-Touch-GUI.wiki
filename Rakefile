require 'rake'
require 'rake/clean'

# if sub dirs are used cd in them
Dir.chdir "."

# process all .md and .markdown files
SOURCE_FILES = Rake::FileList.new("**/*.md", "**/*.markdown") do |fl|
  # exclude files starting with tile, these are vim backup files
  fl.exclude("~*")

  # exlude all files in folder scratch
  fl.exclude(/^scratch\//)

  # exclude files not registered within git
  fl.exclude do |f|
    `git ls-files #{f}`.empty?
  end
end

CLEAN.include(SOURCE_FILES.ext(".html"))

task :default => :html
task :html => SOURCE_FILES.ext(".html")

rule ".html" => ->(f){source_for_html(f)} do |t|
  sh "pandoc -o #{t.name} #{t.source}"
  `echo #{t.name} | tee -a .gitignore`
end



def source_for_html(html_file)
  SOURCE_FILES.detect{|f| f.ext('') == html_file.ext('')}
end

