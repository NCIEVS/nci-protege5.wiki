Requires `curl`, `jq`, and `sed`.

This is a sample call, using `curl`, to retrieve github issues from the nci-protege5 repo and process the `json` output with `jq` (<https://stedolan.github.io/jq/>).  `jq` formats the data into a tab-delimited file, and `sed` is used to clean up the output.  

    curl https://api.github.com/repos/ncievs/nci-protege5/issues?per_page=1000 | jq -r '.[] | {description: .body, title: .title, type: (.labels[].name // ""), milestone: (.milestone.title // ""), status: .state, number: .number}' | jq -c '.' | sed -e 's/{\"description\"://g' -e 's/,\"title\":/\t/g' -e 's/,\"status\":/\t/g' -e 's/,\"number\":/\t/g' -e 's/}//g' -e 's/,\"milestone\":/\t/g' -e 's/,\"type\":/\t/g' -e 's/\\"/\x27/g' -e 's/\\t/    /g' > issues_file.txt