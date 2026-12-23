<template>
  <b-col>
    <b-row>
      <b-col md="9">
        <h2>Your Proposals</h2>
        <p>
          Below is a list of all proposals for which you are either the principal investigator (PI) or a co-investigator.
        </p>
        <p v-if="isStaff">
          With staff view enabled, you will see all proposals in the list. This setting can be updated on your
          <router-link :to="{ name: 'profile' }">profile page</router-link>.
        </p>
        <p>Click on a Proposal ID to view and manage (if you have permissions) details.</p>
        <template v-if="isStaff && semesterAdminTableSemester.id">
          <p>
            Admin only:
            <router-link :to="{ name: 'semesterAdminTable', params: { id: semesterAdminTableSemester.id } }">View All Proposals</router-link>
          </p>
        </template>
      </b-col>
      <b-col md="3">
        <router-link :to="{ name: 'apply' }" class="btn btn-outline-primary btn-block"><i class="fa fa-edit fa-fw"></i> Submit Proposal</router-link>
        <p>
          There {{ calls.count | pluralize('is', 'are') }} currently <router-link :to="{ name: 'apply' }">{{ calls.count }}</router-link> open call{{
            calls.count | pluralize('', 's')
          }}
          for proposals.
        </p>
      </b-col>
    </b-row>
    <proposals-table>
      <template v-slot:empty>
        <div v-if="userProposals.length < 1">
          You are not a member of any proposals. Would you like to <router-link :to="{ name: 'apply' }">submit a proposal?</router-link>
        </div>
        <div v-else>
          No proposals for this semester.
        </div>
      </template>
    </proposals-table>
  </b-col>
</template>
<script>
import $ from 'jquery';
import _ from 'lodash';

import ProposalsTable from '@/components/ProposalsTable.vue';

export default {
  name: 'ProposalList',
  components: {
    ProposalsTable
  },
  filters: {
    pluralize: function(count, singleSuffix, multipleSuffix) {
      return count === 1 ? singleSuffix : multipleSuffix;
    }
  },
  data: function() {
    return {
      calls: { results: [], count: 0 },
      latestSemesters: { results: [], count: 0 }
    };
  },
  computed: {
    observationPortalApiUrl: function() {
      return this.$store.state.urls.observationPortalApi;
    },
    isStaff: function() {
      return this.$store.state.profile.is_staff ? true : false;
    },
    semesterAdminTableSemester: function() {
      return _.get(this.latestSemesters, ['results', 0], {});
    },
    userProposals: function() {
      return this.$store.state.profile.proposals;
    }
  },
  created: function() {
    $.ajax({
      url: this.observationPortalApiUrl + '/api/semesters/?ordering=-start&limit=1'
    }).done(response => {
      this.latestSemesters = response;
    });
    $.ajax({
      url: this.observationPortalApiUrl + '/api/calls/?only_open=true'
    }).done(response => {
      this.calls = response;
    });
  }
};
</script>
